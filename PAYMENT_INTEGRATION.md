# Payment Integration Guide – DehaDa

DehaDa supports **two independent payment methods**:

## 1. Online Payment (PayHere)
- Configuration keys (`appsettings.json` or environment variables):
  - `PayHere:IsSandbox` (`true` for sandbox, `false` for production)
  - `PayHere:MerchantId`
  - `PayHere:MerchantSecret`
- **Workflow**:
  1. Authenticated member calls `POST /api/payments/payhere/checkout/{planId}`.
  2. Server creates a `Pending` payment record and returns the MD5 checkout hash.
  3. PayHere sends server-to-server `POST /api/payments/payhere/notify`.
  4. Backend verifies the `md5sig` checksum against `MerchantSecret`.
  5. Only when `status_code == "2"` and the signature is valid does the backend atomically mark the payment `Approved`, create the `UserSubscription`, and issue an `Invoice` inside a SQL Server transaction.
  - Duplicate callbacks are ignored if the payment is already `Approved`.

## 2. Manual Bank Transfer with Receipt Upload
- **Workflow**:
  1. Member selects a plan and an active Admin-configured bank account (`GET /api/payments/bank-accounts`).
  2. Member transfers funds offline and submits `POST /api/payments/bank-transfer` (`multipart/form-data`) with `receipt` (JPG, PNG, or PDF, max 5MB).
  3. File content is validated (extension + magic bytes + size) and saved to **private storage** outside `wwwroot`.
  4. Payment is created with status `Pending`. **Membership is NEVER activated on upload.**
  5. An authorized `FinanceOfficer` or `Administrator` reviews the queue (`GET /api/payments/bank-transfers/pending`), downloads the receipt privately (`GET /api/payments/receipts/{id}/download`), checks the real bank statement, and calls `POST /api/payments/{paymentId}/review-bank-transfer`.
  6. Approval activates the subscription and creates an invoice inside a SQL Server transaction.
