# Product Requirements Document — Nour Charity System

## 1. Overview

**Product**: Nour (نور) — Charity Association Management System  
**Scope**: Backend API + Database for the existing React frontend  
**Stack**: Node.js · Express · PostgreSQL · Prisma ORM · JWT  
**Currency**: Egyptian Pound (EGP) · **Payments**: Demo/Fake only

---

## 2. User Roles

| Role | Auth Method | Access |
|------|------------|--------|
| **Donor** | Phone + OTP (simulated) | Public site, donate, account, history |
| **Admin (مدير)** | Email + Password | Full admin panel access |
| **Accountant (محاسب)** | Email + Password | Finance, reports, disbursements |
| **Program Coordinator (منسق برامج)** | Email + Password | Programs, projects, beneficiaries |
| **Staff (موظف)** | Email + Password | Limited admin views |

> Roles discovered from `AdminSettings.jsx` users table mock data.

---

## 3. Core Modules

### 3.1 Authentication
- **Admin**: Email/password login → JWT token pair (access + refresh)
- **Donor**: Phone → OTP → verify → register (name, email optional) → JWT
- Token stored in `localStorage`, injected via Axios interceptor
- 401 response clears token and redirects

### 3.2 Programs (البرامج)
CRUD for charity program categories.  
**Fields**: id, name, icon (FA class), color (hex), description, status, createdAt, updatedAt  
**Statuses**: active  
**Evidence**: `AdminPrograms.jsx`, `mockData.js`

### 3.3 Projects (المشاريع)
CRUD for fundraising projects under programs.  
**Fields**: id, programId (FK), title, description, goal (target amount), raised (current), donors (count), image, location, status, createdAt, updatedAt  
**Statuses**: active, completed, pending  
**Evidence**: `AdminProjects.jsx`, `mockData.js`, `ProjectDetails.jsx`

### 3.4 Donations (التبرعات)
Record and track donations from donors.  
**Fields**: id, donorId (FK, nullable for anonymous), projectId (FK, nullable), amount, type, paymentMethod, isAnonymous, isRecurring, recurringFrequency, fullName, phone, email, notes, receiptNumber, status, createdAt  
**Statuses**: completed, pending, refunded  
**Types**: صدقة, زكاة, كفالة يتيم, صدقة جارية, تبرع عام (from `donations.api.js`)  
**Payment Methods**: card, vodafone_cash, instapay, fawry, bank_transfer  
**Evidence**: `Donate.jsx`, `AdminDonations.jsx`, `donations.api.js`

### 3.5 Beneficiaries (المستفيدين)
CRUD for aid recipients.  
**Fields**: id, name, type, phone, nationalId, governorate, address, notes, programId, status, monthlyAid, startDate, membersCount, casesCount, createdAt, updatedAt  
**Statuses**: active, pending, inactive  
**Types**: أسرة (family), فرد (individual), مؤسسة (institution)  
**Evidence**: `AdminBeneficiaries.jsx`, `beneficiaries.api.js`

### 3.6 Finance / Disbursements (المالية)
Track income vs expenses, manage disbursement requests to beneficiaries.  
**Disbursement Fields**: id, beneficiaryId (FK), amount, type, date, status, approvedBy, createdAt  
**Statuses**: pending, approved, completed  
**KPIs**: totalRevenue, totalExpenses, availableBalance, pendingRequests  
**Evidence**: `AdminFinance.jsx`

### 3.7 Reports (التقارير)
Generate and store reports.  
**Fields**: id, title, type, period, generatedAt, generatedBy, fileUrl  
**Types**: donations, beneficiaries, projects, finance  
**Evidence**: `AdminReports.jsx`

### 3.8 Donor Account
Profile management and donation history.  
**Profile Fields**: name, nameEn, email, phone, photo, joinDate  
**Stats**: totalDonations, donationCount, averageDonation  
**Tabs**: overview, donations (history table with receipt), profile (edit)  
**Evidence**: `Account.jsx`

### 3.9 Notifications
In-app notifications for both admin and donor.  
**Fields**: id, userId, title, message, type, isRead, createdAt  
**Evidence**: `NotificationContext.jsx`

### 3.10 Volunteer Applications
Form submissions for volunteer signup.  
**Fields**: id, name, email, phone, area, message, status, createdAt  
**Areas**: medical, education, community, tech, admin, field  
**Evidence**: `Volunteer.jsx`

### 3.11 Contact Messages
Public contact form submissions.  
**Fields**: id, name, email, phone, subject, message, isRead, createdAt  
**Evidence**: `Contact.jsx`

### 3.12 Zakat Calculator
Client-side calculation tool. Links to `/donate?amount=X&type=zakat`.  
**No backend storage needed** — purely client-side math.  
**Evidence**: `ZakatCalculator.jsx`

### 3.13 System Settings
Organization settings and user management.  
**Org Fields**: name, email, phone, address, language, timezone, currency  
**Notification Prefs**: newDonation, disbursementRequest, newBeneficiary, weeklyReport  
**Integrations**: vodafoneCash, fawry, payMob, whatsapp (status: connected/disconnected)  
**Evidence**: `AdminSettings.jsx`

### 3.14 Admin Users Management
CRUD for admin/staff users.  
**Fields**: id, name, email, password (hashed), role, status, createdAt  
**Roles**: مدير, محاسب, منسق برامج, موظف  
**Evidence**: `AdminSettings.jsx` users tab

---

## 4. Key Business Rules

1. **Minimum donation**: 10 EGP
2. **Anonymous donations**: donor info not required, donorId nullable
3. **Receipt generation**: auto-generate receipt number (format: `NRR-{timestamp}`)
4. **Recurring donations**: frequency field (monthly, weekly, etc.) — backend tracks schedule
5. **Disbursements**: require approval workflow (pending → approved → completed)
6. **Soft deletes**: recommended for all entities (deletedAt field)
7. **Audit fields**: createdAt, updatedAt on all tables
8. **Currency**: all amounts in EGP (integer piasters or decimal)
9. **i18n**: API responses should support AR/EN where applicable
