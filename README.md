# Circuit Breakers (Resilience)

####
```bash
npx create-nx-workspace@latest resilience-demo
```
```bash
cd resilience-demo
```
```bash
npm i @nx/nest
```
```bash
npx nx g @nx/nest:app apps/gateway
```
```bash
npx nx g @nx/nest:app apps/payment
```
```bash
npm i opossum axios
```
```bash
npm i --save-dev @types/opossum
```
```bash
code .
```
---

#### `apps/payment/src/app/app.service.ts`
```ts
import { Injectable, HttpException, HttpStatus } from '@nestjs/common';

@Injectable()
export class AppService {
  private isServiceHealthy = true;

  processPayment(amount: number){
    if(!this.isServiceHealthy){
      throw new HttpException(
        'Payment Gateway is down',
        HttpStatus.INTERNAL_SERVER_ERROR
      )
    }
    return { status: 'success', transactionId: `TXN-${Math.floor(Math.random() * 1000000)}`, amount };
  }
  toggleHealth(status: boolean){
    this.isServiceHealthy = status;
    return { status: `Payment service health is set to ${status}` }
  }
}
```
---

#### `apps/payment/src/app/app.controller.ts`
```ts
import { Body, Controller, Get, Post, Query } from '@nestjs/common';
import { AppService } from './app.service';

@Controller('payment')
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Post('process')
  processPayment(@Body() body: { amount: number}){
    return this.appService.processPayment(body.amount)
  }

  @Get('toggle')
  toggleHealth(@Query('status') status: string){
    const isHealth = status == 'true'
    return this.appService.toggleHealth(isHealth)
  }
}
```
---

#### `apps/payment/src/main.ts`
```ts
/**
 * This is not a production server yet!
 * This is only a minimal backend to get started.
 */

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

#### `apps/gateway/src/app/app.service.ts`
```ts
import { Injectable, Logger } from '@nestjs/common';
import axios from 'axios';
import * as CircuitBreaker from 'opossum';

@Injectable()
export class AppService {
  private readonly logger = new Logger(AppService.name);
  private readonly breaker: CircuitBreaker;
  private readonly paymentServiceUrl = 'http://localhost:3001/api/payment/process'

  constructor(){
    const paymentAction = async (amount: number) => {
      return this.executeWithRetry(() => axios.post(this.paymentServiceUrl, { amount }), 3, 1000)
    }
    const options: CircuitBreaker.Options = {
      timeout: 3000,
      errorThresholdPercentage: 50,
      resetTimeout: 10000
    }
    this.breaker = new CircuitBreaker(paymentAction, options);

    this.breaker.fallback((amount: number) => {
      this.logger.warn('Circuit is Open. Fallback Response!')
      return {
        status: 'fallback_active',
        message: 'Payment System is currently busy',
        amount

      }
    })
    this.breaker.on('open', () => this.logger.error('Circuit Breaker State: OPEN(Blocked)'))
    this.breaker.on('close', () => this.logger.log('Circuit Breaker State: CLOSED(Normal)'))
    this.breaker.on('close', () => this.logger.warn('Circuit Breaker State: HALF_OPEN(Testing)'))
  }

  private async executeWithRetry(
    fn: () => Promise<any>,
    retries: number,
    delay: number
  ) : Promise<any>{
    try {
      const response = await fn();
      return response.data;
    } catch (error) {
      if(axios.isAxiosError(error) && error.response && error.request.status>= 400 && error.request.status<500 ) {
        throw error;
      }
      if(retries <= 0){
        throw error
      }
      const jitter = Math.random() * 200;
      const nextDelay = delay * 2 + jitter

      this.logger.warn(`Request Failed!, Retry in ${Math.round(nextDelay)}ms... ${retries} retries left`)

      await new Promise((res) => setTimeout(res, nextDelay))

      return this.executeWithRetry(fn, retries-1, nextDelay);
    }
  }

  async checkout(amount:number){
    return this.breaker.fire(amount)
  }

}
```
---

#### `apps/gateway/src/app/app.controller.ts`
```ts
import { Body, Controller, Post } from '@nestjs/common';
import { AppService } from './app.service';

@Controller('order')
export class AppController {
  constructor(private readonly appService: AppService) {}
  @Post('checkout')
  async checkout(@Body() body: { amount: number }){
    return this.appService.checkout(body.amount)
  }
  
}
```
---

####
```bash
npx nx serve payment
```
```bash
npx nx serve gateway
```
---

<img width="1307" height="390" alt="image" src="https://github.com/user-attachments/assets/056b87ba-3397-4181-943b-befdc3d03125" />

<img width="1303" height="382" alt="image" src="https://github.com/user-attachments/assets/b2d47eef-9894-4801-a4eb-9c4d88061540" />

<img width="1309" height="745" alt="image" src="https://github.com/user-attachments/assets/5f283075-f2e4-4780-9af7-106ea465130b" />
