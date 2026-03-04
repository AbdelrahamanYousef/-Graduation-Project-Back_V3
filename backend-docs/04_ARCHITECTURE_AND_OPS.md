# Architecture, Roles, Stories & Operations

---

## 1. System Architecture — Modular Monolith

```mermaid
graph TB
    subgraph Client
        FE["React Frontend<br/>(Vite + MUI)"]
    end
    
    subgraph Backend["Node.js + Express"]
        GW["API Gateway<br/>/api/v1/*"]
        AUTH["Auth Module"]
        DONATION["Donation Module"]
        PROJECT["Project Module"]
        BENEFICIARY["Beneficiary Module"]
        FINANCE["Finance Module"]
        REPORT["Report Module"]
        NOTIFY["Notification Module"]
        SETTINGS["Settings Module"]
    end
    
    subgraph Data
        DB[(PostgreSQL)]
        PRISMA["Prisma ORM"]
        FILES["File Storage<br/>(Local/S3)"]
    end
    
    FE --> GW
    GW --> AUTH
    GW --> DONATION
    GW --> PROJECT
    GW --> BENEFICIARY
    GW --> FINANCE
    GW --> REPORT
    GW --> NOTIFY
    GW --> SETTINGS
    AUTH --> PRISMA
    DONATION --> PRISMA
    PRISMA --> DB
    REPORT --> FILES
```

### Folder Structure
```
backend/
├── prisma/
│   ├── schema.prisma
│   ├── seed.ts
│   └── migrations/
├── src/
│   ├── app.ts                 # Express setup
│   ├── server.ts              # Entry point
│   ├── config/                # Env, constants
│   ├── middleware/             # auth, errorHandler, validate
│   ├── modules/
│   │   ├── auth/              # controller, service, routes, dto
│   │   ├── donations/
│   │   ├── projects/
│   │   ├── programs/
│   │   ├── beneficiaries/
│   │   ├── finance/
│   │   ├── reports/
│   │   ├── notifications/
│   │   ├── volunteers/
│   │   ├── contact/
│   │   ├── settings/
│   │   ├── users/
│   │   └── dashboard/
│   ├── shared/                # utils, types, errors
│   └── lib/                   # prisma client, jwt, file upload
└── tests/
```

---

## 2. Roles & Permissions Matrix

| Resource | Donor | Staff | Coordinator | Accountant | Manager |
|----------|:-----:|:-----:|:-----------:|:----------:|:-------:|
| **Auth** | Own | Own | Own | Own | Own |
| **Programs** | Read | Read | CRUD | Read | CRUD |
| **Projects** | Read | Read | CRUD | Read | CRUD |
| **Donations** | Create + Own | Read | Read | Read/Export | Full |
| **Beneficiaries** | — | Read | CRUD | Read | CRUD |
| **Disbursements** | — | — | Create | Approve | Full |
| **Reports** | — | Read | Read | CRUD | Full |
| **Finance Stats** | — | — | — | Read | Read |
| **Users** | — | — | — | — | CRUD |
| **Settings** | — | — | — | — | CRUD |
| **Notifications** | Own | Own | Own | Own | Own |
| **Volunteers** | — | Read | Read | — | Full |
| **Contact Messages** | — | Read | — | — | Full |

---

## 3. Key User Stories

### Auth
- **US-01**: As a donor, I can login with my phone number and OTP so I can track my donations
- **US-02**: As a new donor, I can complete my profile (name, email) after OTP verification
- **US-03**: As an admin, I can login with email/password to access the dashboard
- **US-04**: As a donor, I can continue as guest to browse and donate without an account

### Donations
- **US-10**: As a donor, I can select a predefined or custom amount (min 10 EGP)
- **US-11**: As a donor, I can choose a donation type (sadaqah, zakat, etc.)
- **US-12**: As a donor, I can optionally link my donation to a specific project
- **US-13**: As a donor, I can donate anonymously
- **US-14**: As a donor, I can set up a recurring donation
- **US-15**: As a donor, I receive a receipt number and confirmation page after donating
- **US-16**: As an admin, I can view/filter/export all donations

### Projects & Programs
- **US-20**: As an admin, I can CRUD programs with name, icon, color, description
- **US-21**: As an admin, I can CRUD projects with title, program, goal, location, image
- **US-22**: As a donor, I can browse projects filtered by program and search by name
- **US-23**: As a donor, I can view project details with progress, updates, and donate directly

### Beneficiaries & Finance
- **US-30**: As an admin, I can add/edit beneficiaries with personal info and program
- **US-31**: As an admin, I can create disbursement requests for beneficiaries
- **US-32**: As an accountant, I can approve/reject pending disbursements
- **US-33**: As an admin, I can view income vs expense charts and financial KPIs

---

## 4. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| **Performance** | API response < 500ms (p95), pagination for all lists |
| **Security** | JWT with refresh tokens, bcrypt password hashing, rate limiting on auth endpoints, CORS whitelist, Helmet.js headers, input validation (Zod) |
| **Scalability** | Stateless API behind reverse proxy, DB connection pooling |
| **i18n** | Error messages in AR/EN based on `Accept-Language` header |
| **Audit** | `createdAt`, `updatedAt`, `deletedAt` on all entities |
| **Idempotency** | Donation creation supports `idempotencyKey` |
| **File Upload** | Max 5MB images, accept JPEG/PNG/WebP |
| **Demo Payments** | Card validation (Luhn), simulated success after 1-2s delay |

---

## 5. DevOps & Delivery Plan

### Phase 1 — Foundation (Week 1-2)
- Express setup, Prisma schema, migrations, seed data
- Auth module (admin + donor), JWT middleware
- Error handling, validation middleware

### Phase 2 — Core CRUD (Week 3-4)
- Programs, Projects, Beneficiaries modules
- Donations module with demo payment flow
- File upload for project images and donor photos

### Phase 3 — Finance & Reports (Week 5)
- Disbursements with approval workflow
- Dashboard aggregations
- Report generation (PDF/Excel export)

### Phase 4 — Polish (Week 6)
- Notifications module
- Volunteers & Contact modules
- Settings & User management
- Integration testing, documentation

### Deployment
- **Dev**: Docker Compose (Node + PostgreSQL)
- **Staging/Prod**: Railway / Render / VPS with PM2
- **CI/CD**: GitHub Actions → lint → test → build → deploy

---

## 6. Test Strategy

| Layer | Tool | Coverage Target |
|-------|------|----------------|
| **Unit** | Jest | Services, validators, utils — 80% |
| **Integration** | Supertest + Jest | API endpoints with real DB — all critical paths |
| **E2E** | Playwright (optional) | Donation flow, auth flow |
| **Load** | k6 (optional) | Donations endpoint scalability |

### Critical Test Scenarios
1. Donor OTP login → register → profile update
2. Create donation (guest, anonymous, authenticated, recurring)
3. Admin CRUD lifecycle for programs → projects → beneficiaries
4. Disbursement approval workflow (create → approve → complete)
5. Receipt generation and download
6. Idempotent donation creation (duplicate key rejected)
7. Auth guard: unauthorized access returns 401/403
8. Pagination and filtering on all list endpoints
