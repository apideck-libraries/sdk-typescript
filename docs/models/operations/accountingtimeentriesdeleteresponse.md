# AccountingTimeEntriesDeleteResponse

## Example Usage

```typescript
import { AccountingTimeEntriesDeleteResponse } from "@apideck/unify/models/operations";

let value: AccountingTimeEntriesDeleteResponse = {};
```

## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `httpMeta`                                                                               | [components.HTTPMetadata](../../models/components/httpmetadata.md)                       | :heavy_check_mark:                                                                       | N/A                                                                                      |
| `deleteTimeEntryResponse`                                                                | [components.DeleteTimeEntryResponse](../../models/components/deletetimeentryresponse.md) | :heavy_minus_sign:                                                                       | Time Entries                                                                             |
| `unexpectedErrorResponse`                                                                | [components.UnexpectedErrorResponse](../../models/components/unexpectederrorresponse.md) | :heavy_minus_sign:                                                                       | Unexpected error                                                                         |