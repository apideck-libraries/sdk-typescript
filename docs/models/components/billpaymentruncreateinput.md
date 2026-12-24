# BillPaymentRunCreateInput

The body for creating a bill payment run: the writable fields of the model. It requires at least one payment, while a run that is read back can have none after it is deleted.

## Example Usage

```typescript
import { BillPaymentRunCreateInput } from "@apideck/unify/models/components";

let value: BillPaymentRunCreateInput = {
  account: {
    id: "123456",
  },
  transactionDate: new Date("2021-05-01T12:00:00.000Z"),
  reference: "123456",
  payments: [],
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
| `account`                                                                                                                                               | [components.BillPaymentRunCreateInputBankAccount](../../models/components/billpaymentruncreateinputbankaccount.md)                                      | :heavy_check_mark:                                                                                                                                      | The bank account that pays the bills.                                                                                                                   |                                                                                                                                                         |
| `transactionDate`                                                                                                                                       | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                           | :heavy_check_mark:                                                                                                                                      | The date of the payment - YYYY-MM-DDThh:mm:ss.sTZD                                                                                                      | 2021-05-01T12:00:00.000Z                                                                                                                                |
| `reference`                                                                                                                                             | *string*                                                                                                                                                | :heavy_minus_sign:                                                                                                                                      | Optional transaction reference message ie: Debit remittance detail.                                                                                     | 123456                                                                                                                                                  |
| `payments`                                                                                                                                              | [components.BillPaymentRunPaymentCreateInput](../../models/components/billpaymentrunpaymentcreateinput.md)[]                                            | :heavy_check_mark:                                                                                                                                      | The bills that the run pays, one entry per bill.                                                                                                        |                                                                                                                                                         |
| `passThrough`                                                                                                                                           | [components.PassThroughBody](../../models/components/passthroughbody.md)[]                                                                              | :heavy_minus_sign:                                                                                                                                      | The pass_through property allows passing service-specific, custom data or structured modifications in request body when creating or updating resources. |                                                                                                                                                         |