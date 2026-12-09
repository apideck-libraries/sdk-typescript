# AccountingTimeEntriesAllResponse

## Example Usage

```typescript
import { AccountingTimeEntriesAllResponse } from "@apideck/unify/models/operations";

let value: AccountingTimeEntriesAllResponse = {};
```

## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `httpMeta`                                                                               | [components.HTTPMetadata](../../models/components/httpmetadata.md)                       | :heavy_check_mark:                                                                       | N/A                                                                                      |
| `getTimeEntriesResponse`                                                                 | [components.GetTimeEntriesResponse](../../models/components/gettimeentriesresponse.md)   | :heavy_minus_sign:                                                                       | Time Entries                                                                             |
| `unexpectedErrorResponse`                                                                | [components.UnexpectedErrorResponse](../../models/components/unexpectederrorresponse.md) | :heavy_minus_sign:                                                                       | Unexpected error                                                                         |