# Database Design – DehaDa (SQL Server)

## Key Entities & Relationships

```mermaid
erDiagram
    ApplicationUser ||--o{ RefreshToken : has
    ApplicationUser ||--o{ MemberProfile : owns
    ApplicationUser ||--o| ParentProfile : has
    ParentProfile ||--o{ ManagedProfile : manages
    MemberProfile ||--o{ ManagedProfile : subject
    MemberProfile ||--o{ ProfilePhoto : has
    MemberProfile ||--o| FamilyDetail : has
    MemberProfile ||--o| PartnerPreference : has
    MemberProfile ||--o{ ConsentRecord : tracks
    MemberProfile ||--o{ InterestRequest : sends
    MembershipPlan ||--o{ MembershipFeature : includes
    MembershipPlan ||--o{ UserSubscription : defines
    MembershipPlan ||--o{ Payment : purchased_for
    Payment ||--o{ PaymentTransaction : records
    Payment ||--o| BankTransferPayment : details
    BankAccount ||--o{ BankTransferPayment : receives
    BankTransferPayment ||--o{ PaymentReceipt : attaches
    Payment ||--o| PaymentApproval : reviewed_by
    Payment ||--o| Invoice : generates
```

## Indexes & Constraints
- `RefreshTokens.TokenHash` (Unique), `RefreshTokens.UserId`
- `MemberProfiles.ProfileCode` (Unique), `(Status, Visibility, SubjectType)`, `(District, Religion, MaritalStatus)`, `DateOfBirth`
- `ParentProfiles.UserId` (Unique)
- `ManagedProfiles.(ParentProfileId, MemberProfileId)` (Unique)
- `Shortlists.(UserId, TargetProfileId)` (Unique)
- `BlockedUsers.(BlockerUserId, BlockedUserId)` (Unique)
- `MembershipPlans.Code` (Unique)
- `Payments.PaymentNumber` (Unique), `ExternalReference`, `(UserId, Status)`
- `Invoices.InvoiceNumber` (Unique)
- `SystemSettings.Key` (Unique)
- All financial columns use `decimal(18,2)`.
- All entities inherit `BaseEntity` with `CreatedAt`, `UpdatedAt`, `IsDeleted`, and SQL Server `RowVersion`.
