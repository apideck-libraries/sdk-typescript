# ProfitAndLossFilter

## Example Usage

```typescript
import { ProfitAndLossFilter } from "@apideck/unify/models/components";

let value: ProfitAndLossFilter = {
  customerId: "123abc",
  startDate: "2021-01-01",
  endDate: "2021-12-31",
  locationId: "123",
  departmentId: "123",
  accountingMethod: "accrual",
};
```

## Fields

| Field                                                                                                            | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      | Example                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `customerId`                                                                                                     | *string*                                                                                                         | :heavy_minus_sign:                                                                                               | Filter by customer id                                                                                            | 123abc                                                                                                           |
| `startDate`                                                                                                      | *string*                                                                                                         | :heavy_minus_sign:                                                                                               | Filter by start date. If start date is given, end date is required.                                              | 2021-01-01                                                                                                       |
| `endDate`                                                                                                        | *string*                                                                                                         | :heavy_minus_sign:                                                                                               | Filter by end date. If end date is given, start date is required.                                                | 2021-12-31                                                                                                       |
| `locationId`                                                                                                     | *string*                                                                                                         | :heavy_minus_sign:                                                                                               | Filter by location id                                                                                            | 123                                                                                                              |
| `departmentId`                                                                                                   | *string*                                                                                                         | :heavy_minus_sign:                                                                                               | Filter by department id                                                                                          | 123                                                                                                              |
| `accountingMethod`                                                                                               | [components.ProfitAndLossFilterAccountingMethod](../../models/components/profitandlossfilteraccountingmethod.md) | :heavy_minus_sign:                                                                                               | The accounting method used for the report: cash or accrual.                                                      | accrual                                                                                                          |