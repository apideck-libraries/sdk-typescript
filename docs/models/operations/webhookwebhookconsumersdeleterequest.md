# WebhookWebhookConsumersDeleteRequest

## Example Usage

```typescript
import { WebhookWebhookConsumersDeleteRequest } from "@apideck/unify/models/operations";

let value: WebhookWebhookConsumersDeleteRequest = {
  id: "<id>",
  consumerId: "<id>",
};
```

## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        | Example                                                                                            |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `id`                                                                                               | *string*                                                                                           | :heavy_check_mark:                                                                                 | JWT Webhook token that represents the unifiedApi and applicationId associated to the event source. |                                                                                                    |
| `consumerId`                                                                                       | *string*                                                                                           | :heavy_check_mark:                                                                                 | ID of the consumer linked to the webhook.                                                          |                                                                                                    |
| `appId`                                                                                            | *string*                                                                                           | :heavy_minus_sign:                                                                                 | The ID of your Unify application                                                                   | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                            |