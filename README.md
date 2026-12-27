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

####
```ts

```
---

####
```ts

```
---
