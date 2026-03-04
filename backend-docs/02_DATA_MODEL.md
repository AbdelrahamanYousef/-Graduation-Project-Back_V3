# Data Model — Prisma Schema (PostgreSQL)

## Entity-Relationship Overview

```mermaid
erDiagram
    User ||--o{ Disbursement : approves
    User ||--o{ Report : generates
    User ||--o{ Notification : receives
    Donor ||--o{ Donation : makes
    Donor ||--o{ Notification : receives
    Program ||--o{ Project : contains
    Program ||--o{ Beneficiary : serves
    Project ||--o{ Donation : receives
    Beneficiary ||--o{ Disbursement : receives
    Donation }o--|| Donor : "optional (anonymous)"
```

---

## Prisma Schema

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─── ENUMS ──────────────────────────────────────────

enum AdminRole {
  MANAGER        // مدير
  ACCOUNTANT     // محاسب
  COORDINATOR    // منسق برامج
  STAFF          // موظف
}

enum EntityStatus {
  ACTIVE
  INACTIVE
  PENDING
}

enum DonationStatus {
  PENDING
  COMPLETED
  REFUNDED
}

enum DonationType {
  SADAQAH            // صدقة
  ZAKAT              // زكاة
  ORPHAN_SPONSORSHIP // كفالة يتيم
  SADAQAH_JARIYAH    // صدقة جارية
  GENERAL            // تبرع عام
}

enum PaymentMethod {
  CARD
  VODAFONE_CASH
  INSTAPAY
  FAWRY
  BANK_TRANSFER
}

enum DisbursementStatus {
  PENDING
  APPROVED
  COMPLETED
  REJECTED
}

enum BeneficiaryType {
  FAMILY       // أسرة
  INDIVIDUAL   // فرد
  INSTITUTION  // مؤسسة
}

enum ProjectStatus {
  ACTIVE
  COMPLETED
  PENDING
}

enum ReportType {
  DONATIONS
  BENEFICIARIES
  PROJECTS
  FINANCE
}

enum RecurringFrequency {
  WEEKLY
  MONTHLY
  QUARTERLY
  YEARLY
}

enum VolunteerArea {
  MEDICAL
  EDUCATION
  COMMUNITY
  TECH
  ADMIN
  FIELD
}

// ─── MODELS ─────────────────────────────────────────

/// Admin/staff user (email + password auth)
model User {
  id            String      @id @default(cuid())
  name          String
  email         String      @unique
  passwordHash  String
  role          AdminRole   @default(STAFF)
  status        EntityStatus @default(ACTIVE)
  avatarUrl     String?

  approvedDisbursements Disbursement[] @relation("ApprovedBy")
  generatedReports      Report[]
  notifications         Notification[] @relation("UserNotifications")

  createdAt     DateTime    @default(now())
  updatedAt     DateTime    @updatedAt
  deletedAt     DateTime?

  @@map("users")
}

/// Donor (phone + OTP auth)
model Donor {
  id            String      @id @default(cuid())
  phone         String      @unique
  name          String?
  nameEn        String?
  email         String?
  photoUrl      String?
  status        EntityStatus @default(ACTIVE)

  donations     Donation[]
  notifications Notification[] @relation("DonorNotifications")

  createdAt     DateTime    @default(now())
  updatedAt     DateTime    @updatedAt
  deletedAt     DateTime?

  @@map("donors")
}

/// Charity program category
model Program {
  id            String      @id @default(cuid())
  name          String
  icon          String?     // Font Awesome class
  color         String?     // HEX color
  description   String?
  status        EntityStatus @default(ACTIVE)

  projects      Project[]
  beneficiaries Beneficiary[]

  createdAt     DateTime    @default(now())
  updatedAt     DateTime    @updatedAt
  deletedAt     DateTime?

  @@map("programs")
}

/// Fundraising project
model Project {
  id            String        @id @default(cuid())
  programId     String
  program       Program       @relation(fields: [programId], references: [id])
  title         String
  description   String?
  goal          Decimal       @db.Decimal(12, 2)   // target amount EGP
  raised        Decimal       @default(0) @db.Decimal(12, 2)
  donorsCount   Int           @default(0)
  imageUrl      String?
  location      String?
  status        ProjectStatus @default(ACTIVE)

  donations     Donation[]

  createdAt     DateTime      @default(now())
  updatedAt     DateTime      @updatedAt
  deletedAt     DateTime?

  @@index([programId])
  @@index([status])
  @@map("projects")
}

/// Donation transaction
model Donation {
  id                 String            @id @default(cuid())
  donorId            String?           // nullable for anonymous
  donor              Donor?            @relation(fields: [donorId], references: [id])
  projectId          String?           // nullable for general donations
  project            Project?          @relation(fields: [projectId], references: [id])

  amount             Decimal           @db.Decimal(12, 2)
  type               DonationType      @default(GENERAL)
  paymentMethod      PaymentMethod
  status             DonationStatus    @default(PENDING)

  isAnonymous        Boolean           @default(false)
  isRecurring        Boolean           @default(false)
  recurringFrequency RecurringFrequency?

  // Donor info snapshot (for anonymous or guest)
  fullName           String?
  phone              String?
  email              String?
  notes              String?

  receiptNumber      String            @unique
  idempotencyKey     String?           @unique

  createdAt          DateTime          @default(now())
  updatedAt          DateTime          @updatedAt

  @@index([donorId])
  @@index([projectId])
  @@index([status])
  @@index([createdAt])
  @@map("donations")
}

/// Aid recipient
model Beneficiary {
  id            String           @id @default(cuid())
  name          String
  type          BeneficiaryType  @default(FAMILY)
  phone         String?
  nationalId    String?          @unique
  governorate   String?
  address       String?
  notes         String?
  programId     String?
  program       Program?         @relation(fields: [programId], references: [id])
  status        EntityStatus     @default(PENDING)
  monthlyAid    Decimal?         @db.Decimal(10, 2)
  membersCount  Int?
  startDate     DateTime?

  disbursements Disbursement[]

  createdAt     DateTime         @default(now())
  updatedAt     DateTime         @updatedAt
  deletedAt     DateTime?

  @@index([status])
  @@index([programId])
  @@map("beneficiaries")
}

/// Disbursement (money out to beneficiaries)
model Disbursement {
  id              String              @id @default(cuid())
  beneficiaryId   String
  beneficiary     Beneficiary         @relation(fields: [beneficiaryId], references: [id])
  amount          Decimal             @db.Decimal(12, 2)
  type            String              // e.g. "دعم شهري", "علاج طبي"
  status          DisbursementStatus  @default(PENDING)
  approvedById    String?
  approvedBy      User?               @relation("ApprovedBy", fields: [approvedById], references: [id])

  createdAt       DateTime            @default(now())
  updatedAt       DateTime            @updatedAt

  @@index([beneficiaryId])
  @@index([status])
  @@map("disbursements")
}

/// Generated report
model Report {
  id            String      @id @default(cuid())
  title         String
  type          ReportType
  period        String
  fileUrl       String?
  generatedById String
  generatedBy   User        @relation(fields: [generatedById], references: [id])

  createdAt     DateTime    @default(now())

  @@map("reports")
}

/// In-app notification
model Notification {
  id        String   @id @default(cuid())
  title     String
  message   String
  type      String   // e.g. "donation", "disbursement", "system"
  isRead    Boolean  @default(false)

  userId    String?
  user      User?    @relation("UserNotifications", fields: [userId], references: [id])
  donorId   String?
  donor     Donor?   @relation("DonorNotifications", fields: [donorId], references: [id])

  createdAt DateTime @default(now())

  @@index([userId, isRead])
  @@index([donorId, isRead])
  @@map("notifications")
}

/// Volunteer signup
model VolunteerApplication {
  id        String        @id @default(cuid())
  name      String
  email     String
  phone     String
  area      VolunteerArea
  message   String?
  status    EntityStatus  @default(PENDING)

  createdAt DateTime      @default(now())
  updatedAt DateTime      @updatedAt

  @@map("volunteer_applications")
}

/// Contact form message
model ContactMessage {
  id        String   @id @default(cuid())
  name      String
  email     String
  phone     String?
  subject   String
  message   String
  isRead    Boolean  @default(false)

  createdAt DateTime @default(now())

  @@map("contact_messages")
}

/// Organization settings (single row)
model OrgSettings {
  id        String   @id @default("singleton")
  name      String   @default("جمعية نور الخيرية")
  email     String   @default("info@nour-charity.org")
  phone     String   @default("+20 2 1234 5678")
  address   String   @default("القاهرة، مصر")
  language  String   @default("ar")
  timezone  String   @default("Africa/Cairo")
  currency  String   @default("EGP")

  // Notification preferences
  notifyNewDonation       Boolean @default(true)
  notifyDisbursement      Boolean @default(true)
  notifyNewBeneficiary    Boolean @default(false)
  notifyWeeklyReport      Boolean @default(true)

  updatedAt DateTime @updatedAt

  @@map("org_settings")
}
```
