# CompaniesFilter

## Example Usage

```typescript
import { CompaniesFilter } from "@apideck/unify/models/components";

let value: CompaniesFilter = {
  name: "SpaceX",
  updatedSince: new Date("2020-09-30T07:43:32.000Z"),
  createdSince: new Date("2020-09-30T07:43:32.000Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `ids`                                                                                         | *string*                                                                                      | :heavy_minus_sign:                                                                            | Comma-separated list of company IDs to filter by (e.g. `12345,67890`).                        | 12345,67890                                                                                   |
| `name`                                                                                        | *string*                                                                                      | :heavy_minus_sign:                                                                            | Name of the company to filter on                                                              | SpaceX                                                                                        |
| `updatedSince`                                                                                | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           | 2020-09-30T07:43:32.000Z                                                                      |
| `createdSince`                                                                                | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           | 2020-09-30T07:43:32.000Z                                                                      |