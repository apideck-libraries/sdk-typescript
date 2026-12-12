# AccountingInvoicesBatchAddRequest

## Example Usage

```typescript
import { AccountingInvoicesBatchAddRequest } from "@apideck/unify/models/operations";

let value: AccountingInvoicesBatchAddRequest = {
  serviceId: "salesforce",
  companyId: "12345",
  batchInvoicesRequest: {
    items: [
      {
        ref: "item-1",
        data: {
          displayId: "123456",
          type: "service",
          number: "OIT00546",
          customer: {
            id: "12345",
            displayName: "Windsurf Shop",
            email: "boring@boring.com",
          },
          companyId: "12345",
          subsidiary: null,
          locationId: "12345",
          departmentId: "12345",
          invoiceDate: new Date("2020-09-30"),
          dueDate: new Date("2020-09-30"),
          terms: "Net 30 days",
          termsId: "12345",
          poNumber: "90000117",
          reference: "INV-2024-001",
          status: "draft",
          invoiceSent: true,
          currency: "USD",
          currencyRate: 0.69,
          taxInclusive: true,
          subTotal: 27500,
          totalTax: 2500,
          taxCode: "1234",
          discountPercentage: 5.5,
          discountAmount: 25,
          total: 27500,
          balance: 27500,
          deposit: 0,
          customerMemo: "Thank you for your business and have a great day!",
          trackingCategories: [
            {
              id: "123456",
              code: "100",
              name: "New York",
              parentId: "123456",
              parentName: "New York",
            },
          ],
          lineItems: [
            {
              id: "12345",
              rowId: "12345",
              code: "120-C",
              lineNumber: 1,
              description:
                "Model Y is a fully electric, mid-size SUV, with seating for up to seven, dual motor AWD and unparalleled protection.",
              type: "sales_item",
              taxAmount: 27500,
              totalAmount: 27500,
              quantity: 1,
              unitPrice: 27500.5,
              unitOfMeasure: "pc.",
              discountPercentage: 0.01,
              discountAmount: 19.99,
              serviceDate: new Date("2024-01-15"),
              categoryId: "12345",
              locationId: "12345",
              departmentId: "12345",
              subsidiaryId: "12345",
              shippingId: "12345",
              memo: "Some memo",
              prepaid: true,
              item: {
                id: "12344",
                code: "120-C",
                name: "Model Y",
              },
              taxApplicableOn: "Domestic_Purchase_of_Goods_and_Services",
              taxRecoverability: "Fully_Recoverable",
              taxMethod: "Due_to_Supplier",
              worktags: [
                {
                  id: "123456",
                  value: "New York",
                },
              ],
              taxRate: {
                id: "123456",
                code: "N-T",
                rate: 10,
              },
              trackingCategories: [
                {
                  id: "123456",
                  code: "100",
                  name: "New York",
                  parentId: "123456",
                  parentName: "New York",
                },
              ],
              ledgerAccount: {
                id: "123456",
                name: "Bank account",
                nominalCode: "N091",
                code: "453",
                parentId: "123456",
                displayId: "123456",
              },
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
            },
          ],
          billingAddress: {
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
          shippingAddress: {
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
          templateId: "123456",
          sourceDocumentUrl: "https://www.invoicesolution.com/invoice/123456",
          paymentAllocations: [
            {
              id: "123456",
              allocatedAmount: 1000,
              date: new Date("2020-09-30T07:43:32.000Z"),
            },
          ],
          quotes: null,
          paymentMethod: "cash",
          channel: "email",
          language: "EN",
          accountingByRow: false,
          bankAccount: {
            bankName: "Chase Bank",
            accountNumber: "123465",
            accountName: "Main Operating Account",
            accountType: "credit_card",
            iban: "GB33BUKB20201555555555",
            bic: "CHASUS33",
            routingNumber: "021000021",
            bsbNumber: "062-001",
            branchIdentifier: "001",
            bankCode: "BNH",
            currency: "USD",
            country: "US",
          },
          ledgerAccount: {
            id: "123456",
            name: "Bank account",
            nominalCode: "N091",
            code: "453",
            parentId: "123456",
            displayId: "123456",
          },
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
      },
    ],
  },
};
```

## Fields

| Field                                                                                                                                                                                                                                       | Type                                                                                                                                                                                                                                        | Required                                                                                                                                                                                                                                    | Description                                                                                                                                                                                                                                 | Example                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `raw`                                                                                                                                                                                                                                       | *boolean*                                                                                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                                                                          | Include raw response. Mostly used for debugging purposes                                                                                                                                                                                    |                                                                                                                                                                                                                                             |
| `consumerId`                                                                                                                                                                                                                                | *string*                                                                                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                                                                          | ID of the consumer which you want to get or push data from                                                                                                                                                                                  | test-consumer                                                                                                                                                                                                                               |
| `appId`                                                                                                                                                                                                                                     | *string*                                                                                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                                                                          | The ID of your Unify application                                                                                                                                                                                                            | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                                                                                                                                                                     |
| `serviceId`                                                                                                                                                                                                                                 | *string*                                                                                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                                                                          | Provide the service id you want to call (e.g., pipedrive). Required when the consumer has more than one usable connection for this Unified API; without it the request is rejected with a 400 listing the service ids of those connections. | salesforce                                                                                                                                                                                                                                  |
| `companyId`                                                                                                                                                                                                                                 | *string*                                                                                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                                                                          | The ID of the company to scope requests to. For connectors that support multi-company, this overrides the default company configured in connection settings.                                                                                | 12345                                                                                                                                                                                                                                       |
| `batchInvoicesRequest`                                                                                                                                                                                                                      | [components.BatchInvoicesRequest](../../models/components/batchinvoicesrequest.md)                                                                                                                                                          | :heavy_check_mark:                                                                                                                                                                                                                          | N/A                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                             |