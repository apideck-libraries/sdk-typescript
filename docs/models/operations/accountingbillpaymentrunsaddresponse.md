# AccountingBillPaymentRunsAddResponse

## Example Usage

```typescript
import { AccountingBillPaymentRunsAddResponse } from "@apideck/unify/models/operations";

let value: AccountingBillPaymentRunsAddResponse = {};
```

## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `httpMeta`                                                                                         | [components.HTTPMetadata](../../models/components/httpmetadata.md)                                 | :heavy_check_mark:                                                                                 | N/A                                                                                                |
| `createBillPaymentRunResponse`                                                                     | [components.CreateBillPaymentRunResponse](../../models/components/createbillpaymentrunresponse.md) | :heavy_minus_sign:                                                                                 | Bill Payment Runs                                                                                  |
| `unexpectedErrorResponse`                                                                          | [components.UnexpectedErrorResponse](../../models/components/unexpectederrorresponse.md)           | :heavy_minus_sign:                                                                                 | Unexpected error                                                                                   |