# BillPaymentRunPaymentCreateInput

## Example Usage

```typescript
import { BillPaymentRunPaymentCreateInput } from "@apideck/unify/models/components";

let value: BillPaymentRunPaymentCreateInput = {
  billId: "53a7ab6e-2f1c-4bd2-9d0a-4a6f0f3c2b11",
  amount: 49.99,
};
```

## Fields

| Field                                | Type                                 | Required                             | Description                          | Example                              |
| ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ |
| `billId`                             | *string*                             | :heavy_check_mark:                   | ID of the bill that is paid.         | 53a7ab6e-2f1c-4bd2-9d0a-4a6f0f3c2b11 |
| `amount`                             | *number*                             | :heavy_check_mark:                   | Amount paid on the bill.             | 49.99                                |