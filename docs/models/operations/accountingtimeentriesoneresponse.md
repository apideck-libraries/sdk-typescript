# AccountingTimeEntriesOneResponse

## Example Usage

```typescript
import { AccountingTimeEntriesOneResponse } from "@apideck/unify/models/operations";

let value: AccountingTimeEntriesOneResponse = {};
```

## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `httpMeta`                                                                               | [components.HTTPMetadata](../../models/components/httpmetadata.md)                       | :heavy_check_mark:                                                                       | N/A                                                                                      |
| `getTimeEntryResponse`                                                                   | [components.GetTimeEntryResponse](../../models/components/gettimeentryresponse.md)       | :heavy_minus_sign:                                                                       | Time Entries                                                                             |
| `unexpectedErrorResponse`                                                                | [components.UnexpectedErrorResponse](../../models/components/unexpectederrorresponse.md) | :heavy_minus_sign:                                                                       | Unexpected error                                                                         |