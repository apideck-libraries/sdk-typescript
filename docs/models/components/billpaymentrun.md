# BillPaymentRun

One payment from one bank account that settles many bills, possibly of different suppliers. It shows as one transaction on the bank statement.

## Example Usage

```typescript
import { BillPaymentRun } from "@apideck/unify/models/components";

let value: BillPaymentRun = {
  id: "12345",
  account: {
    id: "123456",
    name: "Bank account",
    nominalCode: "N091",
    code: "453",
    parentId: "123456",
    displayId: "123456",
  },
  transactionDate: new Date("2021-05-01T12:00:00.000Z"),
  totalAmount: 149.5,
  currency: "USD",
  reference: "123456",
  status: "authorised",
  reconciled: true,
  payments: [
    {
      id: "123456",
      billId: "53a7ab6e-2f1c-4bd2-9d0a-4a6f0f3c2b11",
      amount: 49.99,
    },
  ],
  updatedAt: new Date("2020-09-30T07:43:32.000Z"),
  passThrough: [
    {
      serviceId: "<id>",
      extendPaths: [
        {
          path: "$.nested.property",
          value: {
            "TaxClassificationRef": {
              "value": "EUC-99990201-V1-00020000",
            },
          },
        },
      ],
    },
  ],
};
```

## Fields

| Field                                                                                                                                                   | Type                                                                                                                                                    | Required                                                                                                                                                | Description                                                                                                                                             | Example                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                                                    | *string*                                                                                                                                                | :heavy_check_mark:                                                                                                                                      | A unique identifier for an object.                                                                                                                      | 12345                                                                                                                                                   |
| `account`                                                                                                                                               | [components.LinkedLedgerAccount](../../models/components/linkedledgeraccount.md)                                                                        | :heavy_minus_sign:                                                                                                                                      | N/A                                                                                                                                                     |                                                                                                                                                         |
| `transactionDate`                                                                                                                                       | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                           | :heavy_minus_sign:                                                                                                                                      | The date of the transaction - YYYY:MM::DDThh:mm:ss.sTZD                                                                                                 | 2021-05-01T12:00:00.000Z                                                                                                                                |
| `totalAmount`                                                                                                                                           | *number*                                                                                                                                                | :heavy_minus_sign:                                                                                                                                      | The sum of the payments in the run.                                                                                                                     | 149.5                                                                                                                                                   |
| `currency`                                                                                                                                              | [components.BillPaymentRunCurrency](../../models/components/billpaymentruncurrency.md)                                                                  | :heavy_minus_sign:                                                                                                                                      | N/A                                                                                                                                                     | USD                                                                                                                                                     |
| `reference`                                                                                                                                             | *string*                                                                                                                                                | :heavy_minus_sign:                                                                                                                                      | Optional transaction reference message ie: Debit remittance detail.                                                                                     | 123456                                                                                                                                                  |
| `status`                                                                                                                                                | [components.BillPaymentRunPaymentStatus](../../models/components/billpaymentrunpaymentstatus.md)                                                        | :heavy_minus_sign:                                                                                                                                      | N/A                                                                                                                                                     | authorised                                                                                                                                              |
| `reconciled`                                                                                                                                            | *boolean*                                                                                                                                               | :heavy_minus_sign:                                                                                                                                      | N/A                                                                                                                                                     | true                                                                                                                                                    |
| `payments`                                                                                                                                              | [components.BillPaymentRunPayment](../../models/components/billpaymentrunpayment.md)[]                                                                  | :heavy_minus_sign:                                                                                                                                      | The bills that the run pays, one entry per bill. Absent on a deleted run when the accounting system no longer returns its payments.                     |                                                                                                                                                         |
| `updatedAt`                                                                                                                                             | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                           | :heavy_minus_sign:                                                                                                                                      | The date and time when the object was last updated.                                                                                                     | 2020-09-30T07:43:32.000Z                                                                                                                                |
| `customMappings`                                                                                                                                        | Record<string, *any*>                                                                                                                                   | :heavy_minus_sign:                                                                                                                                      | When custom mappings are configured on the resource, the result is included here.                                                                       |                                                                                                                                                         |
| `passThrough`                                                                                                                                           | [components.PassThroughBody](../../models/components/passthroughbody.md)[]                                                                              | :heavy_minus_sign:                                                                                                                                      | The pass_through property allows passing service-specific, custom data or structured modifications in request body when creating or updating resources. |                                                                                                                                                         |