# AccountingTimeEntriesAddResponse

## Example Usage

```typescript
import { AccountingTimeEntriesAddResponse } from "@apideck/unify/models/operations";

let value: AccountingTimeEntriesAddResponse = {};
```

## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `httpMeta`                                                                               | [components.HTTPMetadata](../../models/components/httpmetadata.md)                       | :heavy_check_mark:                                                                       | N/A                                                                                      |
| `createTimeEntryResponse`                                                                | [components.CreateTimeEntryResponse](../../models/components/createtimeentryresponse.md) | :heavy_minus_sign:                                                                       | Time Entries                                                                             |
| `unexpectedErrorResponse`                                                                | [components.UnexpectedErrorResponse](../../models/components/unexpectederrorresponse.md) | :heavy_minus_sign:                                                                       | Unexpected error                                                                         |