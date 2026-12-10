---
title: Account Identity Verification
excerpt: Verify an account number and retrieve the consenting customer's identity.
metadata:
  title: Account Identity Verification
  description: Verify an account number and retrieve the consenting customer's identity.
---
Account Identity Verification checks a BSB and account number against a user's shared accounts and returns the consenting customer's available identity information.

Create this insight using [Create an Insight](https://api.basiq.io/reference/createinsight). Account Identity Verification does not have a separate legacy creation endpoint.

Select the Account Identity Verification request branch in the request body selector. Provide one user, the type `ACCOUNT_IDENTITY_VERIFICATION`, and the BSB and account number combined as `accountNumber`:

```json
{
  "users": ["a9242681-8c49-434c-9eeb-e011fba2a0cc"],
  "type": "ACCOUNT_IDENTITY_VERIFICATION",
  "data": {
    "accountNumber": "06200012345678"
  }
}
```

The policy linked to the user's consent must include `account.identity.verification`. Partners should limit this check to one bank per consent.

See [List Insight Types](https://api.basiq.io/reference/getinsighttypes) for the documented insight types and their input schemas.