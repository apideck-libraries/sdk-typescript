# AccountingTimeEntriesUpdateResponse

## Example Usage

```typescript
import { AccountingTimeEntriesUpdateResponse } from "@apideck/unify/models/operations";

let value: AccountingTimeEntriesUpdateResponse = {};
```

## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `httpMeta`                                                                               | [components.HTTPMetadata](../../models/components/httpmetadata.md)                       | :heavy_check_mark:                                                                       | N/A                                                                                      |
| `updateTimeEntryResponse`                                                                | [components.UpdateTimeEntryResponse](../../models/components/updatetimeentryresponse.md) | :heavy_minus_sign:                                                                       | Time Entries                                                                             |
| `unexpectedErrorResponse`                                                                | [components.UnexpectedErrorResponse](../../models/components/unexpectederrorresponse.md) | :heavy_minus_sign:                                                                       | Unexpected error                                                                         |