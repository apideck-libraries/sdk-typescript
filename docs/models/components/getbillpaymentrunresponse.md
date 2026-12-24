# GetBillPaymentRunResponse

Bill Payment Runs

## Example Usage

```typescript
import { GetBillPaymentRunResponse } from "@apideck/unify/models/components";

let value: GetBillPaymentRunResponse = {
  statusCode: 200,
  status: "OK",
  service: "xero",
  resource: "BillPaymentRuns",
  operation: "one",
  data: {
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
  },
  meta: {
    itemsOnPage: 50,
    cursors: {
      previous: "em9oby1jcm06OnBhZ2U6OjE=",
      current: "em9oby1jcm06OnBhZ2U6OjI=",
      next: "em9oby1jcm06OnBhZ2U6OjM=",
    },
    totalCount: 1,
    warnings: [
      {
        type: "downstream_request_failed",
        statusCode: 429,
        operation: "getManager",
      },
    ],
  },
};
```

## Fields

| Field                                                                                                                                          | Type                                                                                                                                           | Required                                                                                                                                       | Description                                                                                                                                    | Example                                                                                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `statusCode`                                                                                                                                   | *number*                                                                                                                                       | :heavy_check_mark:                                                                                                                             | HTTP Response Status Code                                                                                                                      | 200                                                                                                                                            |
| `status`                                                                                                                                       | *string*                                                                                                                                       | :heavy_check_mark:                                                                                                                             | HTTP Response Status                                                                                                                           | OK                                                                                                                                             |
| `service`                                                                                                                                      | *string*                                                                                                                                       | :heavy_check_mark:                                                                                                                             | Apideck ID of service provider                                                                                                                 | xero                                                                                                                                           |
| `resource`                                                                                                                                     | *string*                                                                                                                                       | :heavy_check_mark:                                                                                                                             | Unified API resource name                                                                                                                      | BillPaymentRuns                                                                                                                                |
| `operation`                                                                                                                                    | *string*                                                                                                                                       | :heavy_check_mark:                                                                                                                             | Operation performed                                                                                                                            | one                                                                                                                                            |
| `data`                                                                                                                                         | [components.BillPaymentRun](../../models/components/billpaymentrun.md)                                                                         | :heavy_check_mark:                                                                                                                             | One payment from one bank account that settles many bills, possibly of different suppliers. It shows as one transaction on the bank statement. |                                                                                                                                                |
| `meta`                                                                                                                                         | [components.Meta](../../models/components/meta.md)                                                                                             | :heavy_minus_sign:                                                                                                                             | Response metadata                                                                                                                              |                                                                                                                                                |
| `raw`                                                                                                                                          | Record<string, *any*>                                                                                                                          | :heavy_minus_sign:                                                                                                                             | Raw response from the integration when raw=true query param is provided                                                                        |                                                                                                                                                |