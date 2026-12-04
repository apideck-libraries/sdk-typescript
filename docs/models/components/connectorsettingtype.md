# ConnectorSettingType

The type of the setting. `copy` displays a server-derived value with a copy affordance and `info` displays guidance only. Neither accepts input.

## Example Usage

```typescript
import { ConnectorSettingType } from "@apideck/unify/models/components";

let value: ConnectorSettingType = "select";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"text" | "checkbox" | "tel" | "email" | "url" | "textarea" | "select" | "filtered-select" | "multi-select" | "datetime" | "date" | "time" | "number" | "password" | "copy" | "info" | Unrecognized<string>
```