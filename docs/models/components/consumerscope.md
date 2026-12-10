# ConsumerScope

Which consumers the webhook receives events for. `all`: every consumer. `included`: only the consumers linked to the webhook (see `/webhook/webhooks/{id}/consumers`); with no linked consumers, the webhook receives no events. `excluded`: every consumer except the linked ones; with no linked consumers, the webhook receives the events of every consumer. `included` and `excluded` are available on Enterprise plans.

## Example Usage

```typescript
import { ConsumerScope } from "@apideck/unify/models/components";

let value: ConsumerScope = "all";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"all" | "included" | "excluded" | Unrecognized<string>
```