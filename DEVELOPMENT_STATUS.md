# Development Status – DehaDa

## Completed Modules
- **Backend Solution Architecture**: Clean 5-project modular monolith (`Domain`, `Application`, `Infrastructure`, `API`, `Tests`).
- **Domain Model**: Complete entities & enums for Identity, Profiles, Parent/Guardian management, Consent, Matching, Shortlists, Blocks, Interests, Conversations/Messages, Membership Plans, Subscriptions, Online Payments (PayHere), Manual Bank Transfers + Receipts, Verification, Notifications, Complaints, Audit Logs, CMS, and Config.
- **EF Core + SQL Server**: `DehaDaDbContext` with decimal(18,2) precision, `RowVersion` concurrency tokens, unique constraints, indexes, and automatic UTC timestamps.
- **Database Seeder**: Seeds 7 RBAC roles, default Admin/Finance/Verification/Support accounts, Free/Premium/Platinum plans, bank accounts, languages (`en`, `si`, `ta`), religions, Sri Lankan districts, matching weights, FAQs, and success stories.
- **Authentication & Security**: ASP.NET Core Identity, JWT stored in `HttpOnly` cookies, refresh token rotation, OTP verification endpoints, RBAC policies, private file storage with magic-byte validation.
- **Matching Engine**: Configurable rule-based 0–100 compatibility scoring.
- **Payments (Two Methods)**:
  - PayHere online checkout session generation + server-side MD5 signature verification webhook.
  - Manual Bank Transfer submission + private receipt upload + transactional Admin/Finance approval queue.
- **Real-Time Messaging**: SignalR `ChatHub` with conversation membership authorization.
- **Frontend**: React + TypeScript + Vite + Tailwind CSS design system (Burgundy / Rose Gold / Ivory), trilingual switcher (`EN / සිං / தமி`), Public Home, Partner Search, Membership & Dual Payment Checkout, Login/Register wizard, Member Dashboard, and Admin/Finance Bank Transfer Verification Queue.
- **Automated Tests**: xUnit tests for matching engine, PayHere signature verification, and private file storage validation.

## Pending / Production Integration Items
- Run `dotnet ef migrations add InitialCreate` and `database update` against your target SQL Server instance.
- Configure production `Jwt:Key`, `ConnectionStrings:DefaultConnection`, `PayHere:MerchantId`, and `PayHere:MerchantSecret` via environment variables or secret manager.
- Plug in real SMTP/SendGrid (`IEmailService`) and SMS gateway (`ISmsService`) providers.
- Run `npm install` and `npm run build` in `dehada-frontend/` when online.
