# API Contract — Nour Charity Backend

> Base URL: `/api/v1` · Auth: Bearer JWT · Content-Type: `application/json`

---

## Auth

| Method | Endpoint | Body | Notes |
|--------|----------|------|-------|
| POST | `/auth/admin/login` | `{ email, password }` | Returns `{ token, refreshToken, user }` |
| POST | `/auth/donor/send-otp` | `{ phone }` | Sends OTP (demo: always succeeds) |
| POST | `/auth/donor/verify-otp` | `{ phone, otp }` | Returns `{ token, user, isNewUser }` |
| POST | `/auth/donor/register` | `{ phone, name, nameEn?, email? }` | Complete profile after OTP |
| GET | `/auth/me` | — | Returns current user/donor from token |
| POST | `/auth/logout` | — | Invalidate token |
| POST | `/auth/refresh` | `{ refreshToken }` | New access token |

---

## Programs

| Method | Endpoint | Query | Notes |
|--------|----------|-------|-------|
| GET | `/programs` | `?status=` | List all programs |
| GET | `/programs/:id` | — | Single program with project count |
| POST | `/programs` | `{ name, icon, color, description }` | Admin only |
| PUT | `/programs/:id` | `{ name, icon, color, description }` | Admin only |
| DELETE | `/programs/:id` | — | Soft delete. Admin only |

---

## Projects

| Method | Endpoint | Query | Notes |
|--------|----------|-------|-------|
| GET | `/projects` | `?programId=&status=&search=&page=&limit=` | Paginated list |
| GET | `/projects/:id` | — | Full details with program info |
| POST | `/projects` | `{ programId, title, description, goal, location, image }` | Admin. Multipart for image |
| PUT | `/projects/:id` | Same as POST | Admin |
| DELETE | `/projects/:id` | — | Soft delete. Admin |

---

## Donations

| Method | Endpoint | Query | Notes |
|--------|----------|-------|-------|
| GET | `/donations` | `?projectId=&status=&search=&dateFrom=&dateTo=&page=&limit=` | Admin: all. Donor: own |
| GET | `/donations/:id` | — | Detail with receipt info |
| POST | `/donations` | See body below | Public (guest or authed donor) |
| GET | `/donations/stats` | — | Admin: `{ total, count, average }` |
| GET | `/donations/types` | — | Reference data |
| GET | `/donations/payment-methods` | — | Reference data |
| GET | `/donations/amounts` | — | Suggested amounts `[50, 100, 200, 500, 1000]` |
| GET | `/donations/:id/receipt` | — | Download receipt PDF |

**POST `/donations` body:**
```json
{
  "amount": 500,
  "type": "SADAQAH",
  "paymentMethod": "CARD",
  "projectId": "optional-id",
  "isAnonymous": false,
  "isRecurring": false,
  "recurringFrequency": null,
  "fullName": "أحمد محمد",
  "phone": "01012345678",
  "email": "ahmed@example.com",
  "notes": "optional",
  "idempotencyKey": "uuid-v4",
  "cardDetails": {
    "number": "4111...1111",
    "expiry": "12/25",
    "cvv": "123",
    "name": "AHMED MOHAMED"
  }
}
```

> Card details are **demo only** — validated format but no real charge.

---

## Beneficiaries

| Method | Endpoint | Query | Notes |
|--------|----------|-------|-------|
| GET | `/beneficiaries` | `?status=&search=&page=&limit=` | Admin |
| GET | `/beneficiaries/:id` | — | Detail |
| POST | `/beneficiaries` | `{ name, type, phone, nationalId, governorate, address, notes, programId }` | Admin |
| PUT | `/beneficiaries/:id` | Same fields | Admin |
| DELETE | `/beneficiaries/:id` | — | Soft delete |
| GET | `/beneficiaries/stats` | — | `{ total, active, pending, avgMonthlyAid }` |

---

## Disbursements (Finance)

| Method | Endpoint | Query | Notes |
|--------|----------|-------|-------|
| GET | `/disbursements` | `?status=&page=&limit=` | Admin |
| POST | `/disbursements` | `{ beneficiaryId, amount, type }` | Admin |
| PUT | `/disbursements/:id/approve` | — | Sets status=APPROVED |
| PUT | `/disbursements/:id/reject` | — | Sets status=REJECTED |
| PUT | `/disbursements/:id/complete` | — | Sets status=COMPLETED |
| GET | `/finance/stats` | — | `{ totalRevenue, totalExpenses, balance, pendingCount }` |
| GET | `/finance/monthly` | `?year=` | Monthly income/expense breakdown |

---

## Reports

| Method | Endpoint | Notes |
|--------|----------|-------|
| GET | `/reports` | List generated reports |
| POST | `/reports` | `{ title, type, period }` → generates report |
| GET | `/reports/:id` | Report detail |
| GET | `/reports/:id/download` | Download report file |
| GET | `/reports/quick-stats` | `{ totalDonations, donorCount, newBeneficiaries, completedProjects }` |

---

## Donor Account

| Method | Endpoint | Notes |
|--------|----------|-------|
| GET | `/account/profile` | Donor's profile |
| PUT | `/account/profile` | `{ name, nameEn, email, phone }` |
| PUT | `/account/photo` | Multipart image upload |
| DELETE | `/account/photo` | Remove photo |
| GET | `/account/donations` | Donor's donation history |
| GET | `/account/stats` | `{ totalDonations, donationCount }` |

---

## Notifications

| Method | Endpoint | Notes |
|--------|----------|-------|
| GET | `/notifications` | Current user's notifications |
| PUT | `/notifications/:id/read` | Mark one as read |
| PUT | `/notifications/read-all` | Mark all as read |
| DELETE | `/notifications` | Clear all |

---

## Volunteers & Contact

| Method | Endpoint | Notes |
|--------|----------|-------|
| POST | `/volunteers` | `{ name, email, phone, area, message }` |
| GET | `/volunteers` | Admin: list applications |
| POST | `/contact` | `{ name, email, phone, subject, message }` |
| GET | `/contact` | Admin: list messages |
| PUT | `/contact/:id/read` | Mark as read |

---

## Dashboard

| Method | Endpoint | Notes |
|--------|----------|-------|
| GET | `/dashboard/stats` | KPIs: revenue, activeProjects, pendingCases, monthlyDonations |
| GET | `/dashboard/recent-donations` | Latest 5-10 donations |
| GET | `/dashboard/projects-summary` | Project progress overview |
| GET | `/dashboard/updates` | Recent activity feed |

---

## Settings & Users

| Method | Endpoint | Notes |
|--------|----------|-------|
| GET | `/settings` | Org settings |
| PUT | `/settings` | Update org settings. Admin only |
| GET | `/users` | List admin users |
| POST | `/users` | `{ name, email, password, role }` |
| PUT | `/users/:id` | Update user |
| DELETE | `/users/:id` | Soft delete |

---

## Common Patterns

- **Pagination**: `?page=1&limit=20` → response: `{ data: [], meta: { total, page, limit, pages } }`
- **Errors**: `{ error: { status, message, code } }`
- **Auth header**: `Authorization: Bearer <token>`
- **Soft deletes**: `DELETE` sets `deletedAt`, record excluded from GETs
- **Idempotency**: donations support `idempotencyKey` to prevent duplicates
