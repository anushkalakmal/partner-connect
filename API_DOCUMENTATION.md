# API Documentation – DehaDa

Interactive OpenAPI documentation is served at `/swagger` in Development mode.

## Auth (`/api/auth`)
- `POST /register` – Register Individual or Parent/Guardian account (sets HttpOnly cookies)
- `POST /login` – Authenticate and issue JWT + rotated refresh token cookies
- `POST /refresh` – Rotate refresh token and issue new access cookie
- `POST /logout` – Revoke refresh token and clear cookies
- `GET /me` – Get current authenticated user
- `POST /send-otp` & `POST /verify-otp` – OTP verification workflow

## Profiles & Search (`/api/profiles`)
- `GET /search` – Paginated partner search with privacy & block enforcement
- `GET /mine` – Current user's own / managed profiles
- `POST /` – Create profile (records parent consent automatically for Parent accounts)
- `GET /{id}` / `PUT /{id}` – View / update profile with ownership & visibility checks
- `GET /recommendations/{profileId}` – Rule-based compatibility matches (0–100)
- `POST /shortlist/{targetProfileId}` & `GET /shortlist`
- `POST /block/{targetUserId}`
- `POST /{id}/photos` & `GET /photos/{photoId}`
- `POST /{id}/transfer-to-child/{childUserId}` – Parent-to-child management transfer

## Interests, Messaging & Notifications
- `POST /api/interests`, `GET /incoming`, `GET /sent`, `POST /{id}/respond`, `POST /{id}/withdraw`
- `GET /api/messages/conversations`, `GET/POST /api/messages/conversations/{id}` + SignalR `/hubs/chat`
- `GET /api/notifications`, `POST /api/notifications/{id}/read`

## Payments (`/api/payments`)
- `GET /plans` & `GET /bank-accounts`
- `GET /my-history` & `GET /my-subscription`
- `POST /payhere/checkout/{planId}` & `POST /payhere/notify`
- `POST /bank-transfer` (multipart receipt upload)
- `GET /receipts/{receiptId}/download` (Owner / Finance / Admin only)
- `GET /bank-transfers/pending` & `POST /{paymentId}/review-bank-transfer` (Finance / Admin only)

## Public & Admin
- `GET /api/public/metadata` & `GET /api/public/home`
- `GET /api/admin/dashboard`
- `GET /api/admin/profiles/pending` & `POST /api/admin/profiles/{id}/review`
- `POST /api/admin/bank-accounts` & `POST /api/admin/plans`
- `GET /api/admin/verifications/pending`, `GET /api/admin/complaints`, `GET /api/admin/audit-logs`
