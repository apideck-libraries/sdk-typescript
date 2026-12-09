# GetTimeEntryResponse

Time Entries

## Example Usage

```typescript
import { GetTimeEntryResponse } from "@apideck/unify/models/components";

let value: GetTimeEntryResponse = {
  statusCode: 200,
  status: "OK",
  service: "quickbooks",
  resource: "TimeEntries",
  operation: "one",
  data: {
    id: "12345",
    downstreamId: "12345",
    employee: {
      id: "12345",
      displayId: "EH",
      displayName: "Ester Henderson",
    },
    supplier: {
      id: "12345",
      displayId: "SUPP00101",
      displayName: "Windsurf Shop",
      companyName: "The boring company",
      address: {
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
    },
    userId: "740add2a-a703-4b8a-a670-1093919c2040",
    transactionDate: new Date("2021-05-01T12:00:00.000Z"),
    startTime: new Date("2026-09-01T09:00:00.000Z"),
    endTime: new Date("2026-09-01T13:30:00.000Z"),
    hours: 4.75,
    customer: {
      id: "12345",
      displayId: "CUST00101",
      displayName: "Windsurf Shop",
      companyName: "The boring company",
      email: "boring@boring.com",
    },
    projectId: "12345",
    taskId: "7be77337-feec-4458-bb1b-dbaa5a4aafce",
    item: {
      id: "12344",
      code: "120-C",
      name: "Model Y",
    },
    rebilling: {
      rebillable: true,
      rebillStatus: "billed",
      linkedTransactionId: "txn_abc123",
      linkedTransactionLineId: "line_xyz789",
    },
    hourlyRate: 75,
    costRate: 35,
    description: "Roof tear-off and underlayment",
    status: "approved",
    departmentId: "12345",
    locationId: "12345",
    companyId: "12345",
    trackingCategories: [
      {
        id: "123456",
        code: "100",
        name: "New York",
        parentId: "123456",
        parentName: "New York",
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
    rowVersion: "1-12345",
    updatedBy: "12345",
    createdBy: "12345",
    updatedAt: new Date("2020-09-30T07:43:32.000Z"),
    createdAt: new Date("2020-09-30T07:43:32.000Z"),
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
};
```

## Fields

| Field                                                                                                                                                                                                                                                   | Type                                                                                                                                                                                                                                                    | Required                                                                                                                                                                                                                                                | Description                                                                                                                                                                                                                                             | Example                                                                                                                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `statusCode`                                                                                                                                                                                                                                            | *number*                                                                                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                                                                                      | HTTP Response Status Code                                                                                                                                                                                                                               | 200                                                                                                                                                                                                                                                     |
| `status`                                                                                                                                                                                                                                                | *string*                                                                                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                                                                                      | HTTP Response Status                                                                                                                                                                                                                                    | OK                                                                                                                                                                                                                                                      |
| `service`                                                                                                                                                                                                                                               | *string*                                                                                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                                                                                      | Apideck ID of service provider                                                                                                                                                                                                                          | quickbooks                                                                                                                                                                                                                                              |
| `resource`                                                                                                                                                                                                                                              | *string*                                                                                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                                                                                      | Unified API resource name                                                                                                                                                                                                                               | TimeEntries                                                                                                                                                                                                                                             |
| `operation`                                                                                                                                                                                                                                             | *string*                                                                                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                                                                                      | Operation performed                                                                                                                                                                                                                                     | one                                                                                                                                                                                                                                                     |
| `data`                                                                                                                                                                                                                                                  | [components.TimeEntry](../../models/components/timeentry.md)                                                                                                                                                                                            | :heavy_check_mark:                                                                                                                                                                                                                                      | Hours worked by one person on one date, with what is needed to cost the job and to bill the customer. It is a costing and billing record, not a payroll timesheet: saving one does not post to the general ledger and creates no receivable or payable. |                                                                                                                                                                                                                                                         |
| `meta`                                                                                                                                                                                                                                                  | [components.Meta](../../models/components/meta.md)                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                                      | Response metadata                                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                         |
| `raw`                                                                                                                                                                                                                                                   | Record<string, *any*>                                                                                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                                                                                      | Raw response from the integration when raw=true query param is provided                                                                                                                                                                                 |                                                                                                                                                                                                                                                         |