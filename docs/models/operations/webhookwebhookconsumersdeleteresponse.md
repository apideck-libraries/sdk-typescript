# WebhookWebhookConsumersDeleteResponse

## Example Usage

```typescript
import { WebhookWebhookConsumersDeleteResponse } from "@apideck/unify/models/operations";

let value: WebhookWebhookConsumersDeleteResponse = {};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `httpMeta`                                                                                           | [components.HTTPMetadata](../../models/components/httpmetadata.md)                                   | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `deleteWebhookConsumerResponse`                                                                      | [components.DeleteWebhookConsumerResponse](../../models/components/deletewebhookconsumerresponse.md) | :heavy_minus_sign:                                                                                   | Consumer unlinked                                                                                    |
| `unexpectedErrorResponse`                                                                            | [components.UnexpectedErrorResponse](../../models/components/unexpectederrorresponse.md)             | :heavy_minus_sign:                                                                                   | Unexpected error                                                                                     |