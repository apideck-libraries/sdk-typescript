# GetWebhookConsumersResponse

Linked consumers

## Example Usage

```typescript
import { GetWebhookConsumersResponse } from "@apideck/unify/models/components";

let value: GetWebhookConsumersResponse = {
  statusCode: 200,
  status: "OK",
  data: [
    {
      consumerId: "test_consumer_id",
      createdAt: new Date("2020-09-30T07:43:32.000Z"),
    },
  ],
  meta: {
    itemsOnPage: 50,
    cursors: {
      previous: "em9oby1jcm06OnBhZ2U6OjE=",
      current: "em9oby1jcm06OnBhZ2U6OjI=",
      next: "em9oby1jcm06OnBhZ2U6OjM=",
    },
    totalCount: 1,
    warnings: [
      {
        type: "downstream_request_failed",
        statusCode: 429,
        operation: "getManager",
      },
    ],
  },
  links: {
    previous:
      "https://unify.apideck.com/crm/companies?cursor=em9oby1jcm06OnBhZ2U6OjE%3D",
    current: "https://unify.apideck.com/crm/companies",
    next:
      "https://unify.apideck.com/crm/companies?cursor=em9oby1jcm06OnBhZ2U6OjM",
  },
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                | Example                                                                    |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `statusCode`                                                               | *number*                                                                   | :heavy_check_mark:                                                         | HTTP Response Status Code                                                  | 200                                                                        |
| `status`                                                                   | *string*                                                                   | :heavy_check_mark:                                                         | HTTP Response Status                                                       | OK                                                                         |
| `data`                                                                     | [components.WebhookConsumer](../../models/components/webhookconsumer.md)[] | :heavy_check_mark:                                                         | N/A                                                                        |                                                                            |
| `meta`                                                                     | [components.Meta](../../models/components/meta.md)                         | :heavy_minus_sign:                                                         | Response metadata                                                          |                                                                            |
| `links`                                                                    | [components.Links](../../models/components/links.md)                       | :heavy_minus_sign:                                                         | Links to navigate to previous or next pages through the API                |                                                                            |
| `raw`                                                                      | Record<string, *any*>                                                      | :heavy_minus_sign:                                                         | Raw response from the integration when raw=true query param is provided    |                                                                            |