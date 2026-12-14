# AccountingLocationsUpdateRequest

## Example Usage

```typescript
import { AccountingLocationsUpdateRequest } from "@apideck/unify/models/operations";

let value: AccountingLocationsUpdateRequest = {
  id: "<id>",
  serviceId: "salesforce",
  companyId: "12345",
  accountingLocation: {
    parentId: "12345",
    displayId: "123456",
    companyName: "SpaceX",
    displayName: "11 UT - South Jordan",
    status: "active",
    addresses: [
      {
        id: "123",
        type: "primary",
        string: "25 Spring Street, Blackburn, VIC 3130",
        name: "HQ US",
        line1: "Main street",
        line2: "apt #",
        line3: "Suite #",
        line4: "delivery instructions",
        line5: "Attention: Finance Dept",
        streetNumber: "25",
        city: "San Francisco",
        state: "CA",
        postalCode: "94104",
        country: "US",
        latitude: "40.759211",
        longitude: "-73.984638",
        county: "Santa Clara",
        contactName: "Elon Musk",
        salutation: "Mr",
        phoneNumber: "111-111-1111",
        fax: "122-111-1111",
        email: "elon@musk.com",
        website: "https://elonmusk.com",
        notes: "Address notes or delivery instructions.",
        rowVersion: "1-12345",
      },
    ],
    subsidiaries: [
      {
        name: "SpaceX",
      },
    ],
    rowVersion: "1-12345",
    passThrough: [
      {
        serviceId: "<id>",
        extendPaths: [
          {
            path: "$.nested.property",
            value: {
              "TaxClassificationRef": {
                "value": "EUC-99990201-V1-00020000",
              },
            },
          },
        ],
      },
    ],
  },
};
```

## Fields

| Field                                                                                                                                                                                                                                       | Type                                                                                                                                                                                                                                        | Required                                                                                                                                                                                                                                    | Description                                                                                                                                                                                                                                 | Example                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                                                                                                                                        | *string*                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                          | ID of the record you are acting upon.                                                                                                                                                                                                       |                                                                                                                                                                                                                                             |
| `consumerId`                                                                                                                                                                                                                                | *string*                                                                                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                                                                          | ID of the consumer which you want to get or push data from                                                                                                                                                                                  | test-consumer                                                                                                                                                                                                                               |
| `appId`                                                                                                                                                                                                                                     | *string*                                                                                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                                                                          | The ID of your Unify application                                                                                                                                                                                                            | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                                                                                                                                                                     |
| `serviceId`                                                                                                                                                                                                                                 | *string*                                                                                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                                                                          | Provide the service id you want to call (e.g., pipedrive). Required when the consumer has more than one usable connection for this Unified API; without it the request is rejected with a 400 listing the service ids of those connections. | salesforce                                                                                                                                                                                                                                  |
| `companyId`                                                                                                                                                                                                                                 | *string*                                                                                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                                                                          | The ID of the company to scope requests to. For connectors that support multi-company, this overrides the default company configured in connection settings.                                                                                | 12345                                                                                                                                                                                                                                       |
| `raw`                                                                                                                                                                                                                                       | *boolean*                                                                                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                                                                          | Include raw response. Mostly used for debugging purposes                                                                                                                                                                                    |                                                                                                                                                                                                                                             |
| `accountingLocation`                                                                                                                                                                                                                        | [components.AccountingLocationInput](../../models/components/accountinglocationinput.md)                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                          | N/A                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                             |