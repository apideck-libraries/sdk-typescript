# LedgerAccountsFilterType

Filter by account type. Supported only on a subset of connectors (e.g. QuickBooks, Intuit Enterprise Suite); connectors that do not support it reject `filter[type]` with a `400 UnsupportedFiltersError`. Returns only accounts whose `type` equals the value, so a type the connector never returns yields an empty list.

## Example Usage

```typescript
import { LedgerAccountsFilterType } from "@apideck/unify/models/components";

let value: LedgerAccountsFilterType = "bank";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"accounts_payable" | "accounts_receivable" | "balancesheet" | "bank" | "costs_of_sales" | "credit_card" | "current_asset" | "current_liability" | "equity" | "expense" | "fixed_asset" | "non_current_asset" | "non_current_liability" | "other_asset" | "other_expense" | "other_income" | "other_liability" | "revenue" | "sales" | "other" | Unrecognized<string>
```