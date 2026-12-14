# LeadsFilter

## Example Usage

```typescript
import { LeadsFilter } from "@apideck/unify/models/components";

let value: LeadsFilter = {
  firstName: "Elon",
  lastName: "Musk",
  email: "elon@tesla.com",
  phoneNumber: "1234567890",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `name`                                                                                        | *string*                                                                                      | :heavy_minus_sign:                                                                            | Name of the lead to filter on                                                                 | Elon Musk                                                                                     |
| `firstName`                                                                                   | *string*                                                                                      | :heavy_minus_sign:                                                                            | First name of the lead to filter on                                                           | Elon                                                                                          |
| `lastName`                                                                                    | *string*                                                                                      | :heavy_minus_sign:                                                                            | Last name of the lead to filter on                                                            | Musk                                                                                          |
| `email`                                                                                       | *string*                                                                                      | :heavy_minus_sign:                                                                            | E-mail of the lead to filter on                                                               | elon@tesla.com                                                                                |
| `phoneNumber`                                                                                 | *string*                                                                                      | :heavy_minus_sign:                                                                            | Phone number of the lead to filter on                                                         | 1234567890                                                                                    |
| `updatedSince`                                                                                | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           | 2020-09-30T07:43:32.000Z                                                                      |