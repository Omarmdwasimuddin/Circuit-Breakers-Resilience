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

####
```ts

```
---

####
```ts

```
---
