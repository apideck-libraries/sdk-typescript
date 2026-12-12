# AtsJobsUpdateRequest

## Example Usage

```typescript
import { AtsJobsUpdateRequest } from "@apideck/unify/models/operations";

let value: AtsJobsUpdateRequest = {
  id: "<id>",
  serviceId: "salesforce",
  job: {
    slug: "ceo",
    title: "CEO",
    sequence: 3,
    visibility: "internal",
    status: "completed",
    code: "123-OC",
    language: "EN",
    employmentTerms: "full-time",
    experience: "Director/ Vice President",
    location: "San Francisco",
    remote: true,
    requisitionId: "abc123",
    department: {
      name: "R&D",
      code: "2",
      description: "R&D",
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
    branch: {
      name: "HQ NY",
    },
    recruiters: [
      "a0d636c6-43b3-4bde-8c70-85b707d992f4",
    ],
    hiringManagers: [
      "123456",
    ],
    followers: [
      "a0d636c6-43b3-4bde-8c70-85b707d992f4",
      "a98lfd96-43b3-4bde-8c70-85b707d992e6",
    ],
    description: "A description",
    blocks: [
      {
        title: "string",
        content: "string",
      },
    ],
    closing: "The closing section of the job description",
    closingDate: new Date("2020-10-30"),
    salary: {
      min: 8000,
      max: 10000,
      currency: "USD",
      interval: "year",
    },
    links: [
      {
        type: "job_portal",
        url: "https://app.intercom.io/contacts/12345",
      },
    ],
    confidential: false,
    availableToEmployees: false,
    tags: [
      "New",
    ],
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
    customFields: [
      {
        id: "2389328923893298",
        name: "employee_level",
        refName: "Marketing",
        description: "Employee Level",
        value: "Uses Salesforce and Marketo",
      },
    ],
    deleted: true,
    ownerId: "54321",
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
| `raw`                                                                                                                                                                                                                                       | *boolean*                                                                                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                                                                          | Include raw response. Mostly used for debugging purposes                                                                                                                                                                                    |                                                                                                                                                                                                                                             |
| `job`                                                                                                                                                                                                                                       | [components.JobInput](../../models/components/jobinput.md)                                                                                                                                                                                  | :heavy_check_mark:                                                                                                                                                                                                                          | N/A                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                             |