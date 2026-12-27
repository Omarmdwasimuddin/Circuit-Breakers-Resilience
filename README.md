# Circuit Breaker (Resilience): NestJS + Nx + Opossum

এই গাইডে দুটি service বানাবো: `gateway` ও `payment`। Payment service বন্ধ বা অসুস্থ হলে gateway কীভাবে **retry** করে এবং **circuit breaker** দিয়ে নিজেকে বাঁচায়, সেটি দেখবো।

---

## ১. পুরো ব্যাপারটা এক নজরে

```text
Client ──> gateway (3000) ──[Circuit Breaker + Retry]──> payment (3001)
                   │
                   └── payment কাজ না করলে ──> Fallback response
```

### Circuit breaker-এর তিনটি অবস্থা

```text
CLOSED ──(বারবার failure)──> OPEN ──(১০ সেকেন্ড পর)──> HALF_OPEN
   ▲                           ▲                          │
   │                           └────(test fail)───────────┤
   └──────────────(test সফল)──────────────────────────────┘
```

| অবস্থা | সহজ অর্থ |
|---|---|
| **CLOSED** | সব স্বাভাবিক, request যাচ্ছে |
| **OPEN** | Request আটকানো, সাথে সাথে fallback |
| **HALF_OPEN** | একটি request পাঠিয়ে পরীক্ষা করা হচ্ছে |

| শব্দ | সহজ অর্থ |
|---|---|
| **Retry** | Fail হলে আবার চেষ্টা করা |
| **Backoff** | প্রতিবার আগের চেয়ে বেশি অপেক্ষা করা |
| **Jitter** | অপেক্ষার সময়ে সামান্য random যোগ, যাতে সবাই একসাথে retry না করে |
| **Fallback** | আসল কাজ না হলে বিকল্প response |

---

## ২. Project তৈরি

```bash
npx create-nx-workspace@latest resilience-demo
cd resilience-demo
npm i -D @nx/nest
npx nx g @nx/nest:app apps/gateway
npx nx g @nx/nest:app apps/payment
npm i opossum axios
npm i -D @types/opossum
code .
```

---

## ৩. Payment Service

**File:** `apps/payment/src/app/app.service.ts`

```ts
import { Injectable, HttpException, HttpStatus } from '@nestjs/common';

@Injectable()
export class AppService {
  private isServiceHealthy = true;

  processPayment(amount: number) {
    if (!this.isServiceHealthy) {
      throw new HttpException(
        'Payment Gateway is down',
        HttpStatus.INTERNAL_SERVER_ERROR,
      );
    }
    return {
      status: 'success',
      transactionId: `TXN-${Math.floor(Math.random() * 1000000)}`,
      amount,
    };
  }

  toggleHealth(status: boolean) {
    this.isServiceHealthy = status;
    return { status: `Payment service health is set to ${status}` };
  }
}
```

**File:** `apps/payment/src/app/app.controller.ts`

```ts
import { Body, Controller, Get, Post, Query } from '@nestjs/common';
import { AppService } from './app.service';

@Controller('payment')
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Post('process')
  processPayment(@Body() body: { amount: number }) {
    return this.appService.processPayment(body.amount);
  }

  @Get('toggle')
  toggleHealth(@Query('status') status: string) {
    return this.appService.toggleHealth(status === 'true');
  }
}
```

`toggle` route দিয়ে আমরা ইচ্ছা করে service-কে "অসুস্থ" বানাতে পারি।

**File:** `apps/payment/src/main.ts`

```ts
import { Logger } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app/app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  const globalPrefix = 'api';
  app.setGlobalPrefix(globalPrefix);
  const port = process.env.PORT || 3001;
  await app.listen(port);
  Logger.log(
    `🚀 Payment Service is running on: http://localhost:${port}/${globalPrefix}`,
  );
}

bootstrap();
```

---

## ৪. Gateway Service

**File:** `apps/gateway/src/app/app.service.ts`

```ts
import { HttpException, Injectable, Logger } from '@nestjs/common';
import axios from 'axios';
import * as CircuitBreaker from 'opossum';

@Injectable()
export class AppService {
  private readonly logger = new Logger(AppService.name);
  private readonly breaker: CircuitBreaker;
  private readonly paymentServiceUrl =
    'http://localhost:3001/api/payment/process';

  constructor() {
    const paymentAction = async (amount: number) => {
      return this.executeWithRetry(
        () =>
          axios.post(this.paymentServiceUrl, { amount }, { timeout: 500 }),
        2,
        100,
      );
    };

    const options: CircuitBreaker.Options = {
      timeout: 3000,
      errorThresholdPercentage: 50,
      resetTimeout: 10000,
      volumeThreshold: 5,
      // true হলে error-টি circuit-এর failure হিসেবে গোনা হবে না
      errorFilter: (error: any) =>
        !!error.response && error.response.status < 500,
    };
    this.breaker = new CircuitBreaker(paymentAction, options);

    this.breaker.fallback((amount: number) => {
      this.logger.warn('Payment unavailable. Fallback Response!');
      return {
        status: 'fallback_active',
        message: 'Payment System is currently busy',
        amount,
      };
    });

    this.breaker.on('open', () =>
      this.logger.error('Circuit Breaker State: OPEN (Blocked)'),
    );
    this.breaker.on('halfOpen', () =>
      this.logger.warn('Circuit Breaker State: HALF_OPEN (Testing)'),
    );
    this.breaker.on('close', () =>
      this.logger.log('Circuit Breaker State: CLOSED (Normal)'),
    );
  }

  private async executeWithRetry(
    fn: () => Promise<any>,
    retries: number,
    delay: number,
  ): Promise<any> {
    try {
      const response = await fn();
      return response.data;
    } catch (error) {
      // 4xx মানে request-এই ভুল, retry করে লাভ নেই
      if (
        axios.isAxiosError(error) &&
        error.response &&
        error.response.status >= 400 &&
        error.response.status < 500
      ) {
        throw error;
      }
      if (retries <= 0) {
        throw error;
      }
      const jitter = Math.random() * 200;
      const nextDelay = delay * 2 + jitter;

      this.logger.warn(
        `Request failed! Retry in ${Math.round(nextDelay)}ms... ${retries} retries left`,
      );

      await new Promise((res) => setTimeout(res, nextDelay));

      return this.executeWithRetry(fn, retries - 1, nextDelay);
    }
  }

  async checkout(amount: number) {
    try {
      return await this.breaker.fire(amount);
    } catch (error) {
      if (axios.isAxiosError(error) && error.response) {
        throw new HttpException(
          error.response.data as object,
          error.response.status,
        );
      }
      throw error;
    }
  }
}
```

**File:** `apps/gateway/src/app/app.controller.ts`

```ts
import { Body, Controller, Post } from '@nestjs/common';
import { AppService } from './app.service';

@Controller('order')
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Post('checkout')
  async checkout(@Body() body: { amount: number }) {
    return this.appService.checkout(body.amount);
  }
}
```

### Setting-গুলোর মানে

| Setting | মান | কাজ |
|---|---|---|
| Axios `timeout` | 500ms | একটি চেষ্টা সর্বোচ্চ কতক্ষণ অপেক্ষা করবে |
| Retry | ২ বার | মোট ৩ বার চেষ্টা |
| Breaker `timeout` | 3000ms | সব retry মিলিয়ে সর্বোচ্চ সময় |
| `errorThresholdPercentage` | 50 | অর্ধেকের বেশি fail হলে circuit open |
| `volumeThreshold` | 5 | অন্তত ৫টি request না হলে open হবে না |
| `resetTimeout` | 10000ms | Open হওয়ার কতক্ষণ পর আবার পরীক্ষা |

> 💡 **মনে রাখো:** সব retry-র মোট সময় breaker-এর `timeout`-এর চেয়ে কম হতে হবে। না হলে user fallback পেয়ে যাওয়ার পরও পেছনে retry চলতে থাকে।

---

## ৫. Run করা

দুটি আলাদা terminal-এ:

```bash
npx nx serve payment
```

```bash
npx nx serve gateway
```

---

## ৬. Test করা

**ধাপ ১: স্বাভাবিক অবস্থা**

```bash
curl -X POST http://localhost:3000/api/order/checkout \
  -H "Content-Type: application/json" \
  -d '{"amount": 500}'
```

`"status":"success"` আসবে।

**ধাপ ২: Payment service অসুস্থ করো**

```bash
curl "http://localhost:3001/api/payment/toggle?status=false"
```

**ধাপ ৩: Checkout কয়েকবার চালাও**

প্রথমে retry log ও `fallback_active` দেখবে। কয়েকটি failure-এর পর `OPEN` log আসবে, তখন আর retry ছাড়াই সাথে সাথে fallback আসবে।

**ধাপ ৪: আবার সুস্থ করো**

```bash
curl "http://localhost:3001/api/payment/toggle?status=true"
```

১০ সেকেন্ড অপেক্ষা করে checkout চালাও। Log-এ `HALF_OPEN`, তারপর `CLOSED` আসবে। ✅

---

## ৭. Output screenshot

<img width="1307" height="390" alt="Output 1" src="https://github.com/user-attachments/assets/056b87ba-3397-4181-943b-befdc3d03125" />

<img width="1303" height="382" alt="Output 2" src="https://github.com/user-attachments/assets/b2d47eef-9894-4801-a4eb-9c4d88061540" />

<img width="1309" height="745" alt="Output 3" src="https://github.com/user-attachments/assets/5f283075-f2e4-4780-9af7-106ea465130b" />

---

## ৮. সমস্যা হলে

| সমস্যা | কী দেখবে |
|---|---|
| সবসময় `fallback_active` | `payment` service চালু আছে কিনা, `toggle` `true` কিনা |
| `CircuitBreaker` import বা `new`-তে error | `import CircuitBreaker from 'opossum'` দিয়ে দেখো, সাথে `tsconfig`-এ `esModuleInterop: true` |
| Port already in use | 3000 বা 3001-এ অন্য কিছু চলছে কিনা |

---

## ৯. ⚠️ Production-এর আগে: Payment retry নিয়ে সতর্কতা

Payment request timeout হলেও টাকা **কেটে যেতে পারে**, শুধু response আসেনি। তখন retry করলে **দুইবার charge** হওয়ার ঝুঁকি থাকে। তাই:

- প্রতিটি order-এর জন্য একটি **idempotency key** পাঠাও। Payment service একই key দুইবার process করবে না।
- Fallback মানে "payment fail" ধরে নেবে না। Status **pending** রেখে পরে যাচাই করো।
- `toggle` route শুধু demo-র জন্য, production-এ রাখবে না।
