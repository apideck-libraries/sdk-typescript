# TimeEntryUpdateInputStatus

Approval and posting status of the time entry, for systems with a time approval flow. `posted` means the accounting system has posted the time to its ledger or journals. Approved and posted time usually can no longer be changed. Most systems set the status through their own approval flow; whether it can be written depends on the connector.

## Example Usage

```typescript
import { TimeEntryUpdateInputStatus } from "@apideck/unify/models/components";

let value: TimeEntryUpdateInputStatus = "approved";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"draft" | "pending_approval" | "approved" | "rejected" | "posted" | "other" | Unrecognized<string>
```