# AccountingBillPaymentRunsAllResponse

## Example Usage

```typescript
import { AccountingBillPaymentRunsAllResponse } from "@apideck/unify/models/operations";

let value: AccountingBillPaymentRunsAllResponse = {};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `httpMeta`                                                                                     | [components.HTTPMetadata](../../models/components/httpmetadata.md)                             | :heavy_check_mark:                                                                             | N/A                                                                                            |
| `getBillPaymentRunsResponse`                                                                   | [components.GetBillPaymentRunsResponse](../../models/components/getbillpaymentrunsresponse.md) | :heavy_minus_sign:                                                                             | Bill Payment Runs                                                                              |
| `unexpectedErrorResponse`                                                                      | [components.UnexpectedErrorResponse](../../models/components/unexpectederrorresponse.md)       | :heavy_minus_sign:                                                                             | Unexpected error                                                                               |