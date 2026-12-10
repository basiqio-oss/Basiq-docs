---
api:
  file: insights.json
  operationId: getInsightTypes
hidden: false
---
The following insight types and their input fields are documented for [Create an Insight](https://api.basiq.io/reference/createinsight). See the request schema for required and optional fields.

| Insight type | Input fields in `data` |
| --- | --- |
| `ACCOUNT_VERIFICATION` | `accountNumber`, `accountType` |
| `BALANCE_VERIFICATION` | `balance` |
| `IDENTITY_VERIFICATION` | `name`, `email`, `phone`, `address` |
| `INCOME_VERIFICATION` | `income` |
| `EXPENSE_RATIO_VERIFICATION` | `expense` |
| `ACCOUNT_IDENTITY_VERIFICATION` | `accountNumber` |