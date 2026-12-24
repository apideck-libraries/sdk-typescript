# BillPaymentRunPayment

## Example Usage

```typescript
import { BillPaymentRunPayment } from "@apideck/unify/models/components";

let value: BillPaymentRunPayment = {
  id: "123456",
  billId: "53a7ab6e-2f1c-4bd2-9d0a-4a6f0f3c2b11",
  amount: 49.99,
};
```

## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      | Example                                                                                          |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `id`                                                                                             | *string*                                                                                         | :heavy_minus_sign:                                                                               | ID of the bill payment that the run made for this bill. Read it with the Bill Payments resource. | 123456                                                                                           |
| `billId`                                                                                         | *string*                                                                                         | :heavy_check_mark:                                                                               | ID of the bill that is paid.                                                                     | 53a7ab6e-2f1c-4bd2-9d0a-4a6f0f3c2b11                                                             |
| `amount`                                                                                         | *number*                                                                                         | :heavy_check_mark:                                                                               | Amount paid on the bill.                                                                         | 49.99                                                                                            |