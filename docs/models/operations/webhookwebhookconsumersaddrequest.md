# WebhookWebhookConsumersAddRequest

## Example Usage

```typescript
import { WebhookWebhookConsumersAddRequest } from "@apideck/unify/models/operations";

let value: WebhookWebhookConsumersAddRequest = {
  id: "<id>",
  addWebhookConsumersRequest: {
    consumerIds: [
      "test_consumer_id",
    ],
  },
};
```

## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        | Example                                                                                            |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `id`                                                                                               | *string*                                                                                           | :heavy_check_mark:                                                                                 | JWT Webhook token that represents the unifiedApi and applicationId associated to the event source. |                                                                                                    |
| `appId`                                                                                            | *string*                                                                                           | :heavy_minus_sign:                                                                                 | The ID of your Unify application                                                                   | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                            |
| `addWebhookConsumersRequest`                                                                       | [components.AddWebhookConsumersRequest](../../models/components/addwebhookconsumersrequest.md)     | :heavy_check_mark:                                                                                 | N/A                                                                                                |                                                                                                    |