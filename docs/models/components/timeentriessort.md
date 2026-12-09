# TimeEntriesSort

## Example Usage

```typescript
import { TimeEntriesSort } from "@apideck/unify/models/components";

let value: TimeEntriesSort = {
  by: "transaction_date",
  direction: "desc",
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  | Example                                                                      |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `by`                                                                         | [components.TimeEntriesSortBy](../../models/components/timeentriessortby.md) | :heavy_minus_sign:                                                           | The field on which to sort the Time Entries                                  | transaction_date                                                             |
| `direction`                                                                  | [components.SortDirection](../../models/components/sortdirection.md)         | :heavy_minus_sign:                                                           | The direction in which to sort the results                                   |                                                                              |