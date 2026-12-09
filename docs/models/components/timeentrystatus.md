# TimeEntryStatus

Approval and posting status of the time entry, for systems with a time approval flow. `posted` means the accounting system has posted the time to its ledger or journals. Approved and posted time usually can no longer be changed. Most systems set the status through their own approval flow; whether it can be written depends on the connector.

## Example Usage

```typescript
import { TimeEntryStatus } from "@apideck/unify/models/components";

let value: TimeEntryStatus = "approved";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"draft" | "pending_approval" | "approved" | "rejected" | "posted" | "other" | Unrecognized<string>
```