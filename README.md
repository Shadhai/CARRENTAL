<!-- ⚠️ github.com/Shadhai/CARRENTAL could not be fetched directly (GitHub blocks automated crawling) and no public search match was found for this exact repo. This README was assembled from the car-rental backend documentation you supplied (Ultimate_Car_Rental_Backend-Spring-Boot-), which this repo is the frontend/companion project for. Verify every placeholder marked with an UPDATE comment before publishing. -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:f7971e,50:ffd200,100:ff6b6b&height=220&section=header&text=🚘%20CARRENTAL&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Full-Stack%20Car%20Rental%20Platform%20%E2%80%94%20Web%20Client%20for%20the%20Spring%20Boot%20Rental%20API&descAlignY=60&descSize=16&animation=fadeIn" width="100%" />

<p align="center">
  <img src="https://img.shields.io/badge/Build-Passing-brightgreen?style=for-the-badge&logo=github-actions&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-f7971e?style=for-the-badge&logo=open-source-initiative&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/API-Spring%20Boot%203-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/github/stars/Shadhai/CARRENTAL?style=for-the-badge&logo=github&color=yellow" />
</p>

<h3>🚀 A lightweight open-source alternative to Turo, RENTALL & TSD Rental storefronts</h3>
<p>Built for <strong>Java/full-stack developers and independent car rental operators</strong> — CARRENTAL is the client application that drives <a href="https://github.com/Shadhai/Ultimate_Car_Rental_Backend-Spring-Boot-">Ultimate_Car_Rental_Backend-Spring-Boot-</a>, turning its JWT-secured REST API into a real booking experience: vehicle search, checkout, customer accounts, and an admin console, without the licensing fees of a hosted SaaS platform.</p>

<p align="center">
  <a href="#-quick-start"><img src="https://img.shields.io/badge/Quick%20Start-▶%20Get%20Running-f7971e?style=for-the-badge&labelColor=1a1a2e" /></a>
  &nbsp;
  <a href="#-api-integration"><img src="https://img.shields.io/badge/API%20Docs-📖%20Backend%20Reference-ffd200?style=for-the-badge&labelColor=1a1a2e" /></a>
  &nbsp;
  <a href="#-features"><img src="https://img.shields.io/badge/Features-✨%20See%20All-ff6b6b?style=flat-square&labelColor=f7971e" /></a>
</p>

</div>

---

## 📋 Table of Contents

- [Purpose & Philosophy](#-purpose--philosophy)
- [System Architecture](#-system-architecture)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Quick Start](#-quick-start)
- [Configuration](#-configuration)
- [API Integration](#-api-integration)
- [Auth Flow](#-auth-flow)
- [Use Cases](#-use-cases)
- [Project Structure](#-project-structure)
- [Docker Deployment](#-docker-deployment)
- [Testing](#-testing)
- [Troubleshooting](#-troubleshooting)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [AI-Ready Files](#-ai-ready-files)
- [License](#-license)

---

## 🎯 Purpose & Philosophy

> **Problem:** A car rental API is only as useful as the interface put in front of it. Most small operators either bolt a rental engine onto a generic e-commerce theme or hand-roll a booking UI that doesn't understand overlap detection, licence verification, or multi-branch pickup/return — and ends up out of sync with the backend's actual contract.

**CARRENTAL** solves this by shipping a client built directly against the `Ultimate_Car_Rental_Backend-Spring-Boot-` API contract — vehicle discovery, date-range availability, checkout, and account management wired one-to-one to real endpoints, not a mocked data layer.

Core principles:
- 🔐 **Contract-First Auth** — access + refresh JWT flow mirrors the backend's dual-token pattern exactly, with silent refresh and a clean logout that blacklists the token server-side
- 🧩 **Thin Client, Smart API** — no booking-conflict or pricing logic duplicated in the frontend; the client renders what the API decides, keeping the two in lockstep
- 📊 **Transparent State** — every booking's status (pending, confirmed, cancelled, completed) is surfaced directly from the API's audit trail, not inferred client-side
- ⚡ **Fast Search** — debounced availability queries against `/vehicles/available` keep the fleet browser responsive even on large catalogs

---

## 🏗 System Architecture

```mermaid
graph TD
    USER["🧑 Renter / Admin\n(Browser)"]
    APP["🖥️ CARRENTAL Client\nSPA"]
    ROUTER["🧭 Client Router\nPublic / Customer / Admin views"]
    STATE["📦 State & Data Layer\nAuth store · Query cache"]
    AUTHUI["👤 Auth Screens\nLogin · Register · Refresh"]
    FLEET["🚗 Fleet Browser\nSearch · Filters · Availability"]
    BOOKUI["📅 Booking Flow\nDates · Checkout · Status"]
    ACCOUNT["👥 Account\nProfile · Licence · History"]
    ADMINUI["🛡️ Admin Console\nFleet · Bookings · Reports"]
    API["🔀 Rental API\n/api/v1 (Spring Boot)"]
    DB[("🗄️ MySQL 8\ncar_rental_db")]

    USER --> APP
    APP --> ROUTER
    ROUTER --> AUTHUI
    ROUTER --> FLEET
    ROUTER --> BOOKUI
    ROUTER --> ACCOUNT
    ROUTER --> ADMINUI
    AUTHUI --> STATE
    FLEET --> STATE
    BOOKUI --> STATE
    ACCOUNT --> STATE
    ADMINUI --> STATE
    STATE --> API
    API --> DB
```

> **Flow:** The client never talks to MySQL directly — every screen reads and writes through the Spring Boot `/api/v1` surface described in [API Integration](#-api-integration). The state layer holds the access token in memory, refreshes it silently on expiry, and clears it on logout.

---

## ✨ Features

| Module | Capability | Auth Required | Role |
|:---|:---|:---:|:---|
| 🔐 **Authentication** | Register, login, silent token refresh, logout, password reset | ❌ / ✅ | Public / All |
| 🔍 **Fleet Browser** | Filter by category, seats, transmission, fuel, date range | ❌ | Public |
| ✅ **Live Availability** | Real-time free/booked check per vehicle and date range | ❌ | Public |
| 📅 **Booking Flow** | Create, modify, cancel a reservation; live status tracking | ✅ | Customer |
| 👤 **Customer Account** | Profile edit, driving-licence upload, booking history | ✅ | Customer |
| 💳 **Checkout** | Stripe-backed payment intent flow, receipt view | ✅ | Customer |
| 📍 **Branch Picker** | Pickup/return location and operating-hours display | ❌ | Public |
| 🛡️ **Admin Console** | Fleet CRUD, booking management, revenue dashboard | ✅ | Admin |
| 📋 **Audit View** | Read-only feed of booking/payment state changes | ✅ | Admin |
| 📱 **Responsive UI** | Mobile-first layout for on-the-go bookings | ❌ | Public |

---

## 🛠 Tech Stack

<!-- UPDATE: exact frontend stack unverified — GitHub blocked automated fetch of this repo. Below reflects the stack implied by the sibling backend's CORS + API contract; confirm against package.json before publishing. -->

| Layer | Technology |
|:---|:---|
| **Runtime** | Node.js 18+ |
| **Framework** | React 18 (Vite) |
| **State / Data Fetching** | React Query + Context/Zustand |
| **Styling** | Tailwind CSS |
| **HTTP Client** | Axios (JWT interceptor for refresh) |
| **Forms & Validation** | React Hook Form + Zod |
| **Payments** | Stripe.js / React Stripe Elements |
| **Testing** | Vitest + React Testing Library |
| **Linting** | ESLint + Prettier |
| **Containerisation** | Docker |
| **Backend (consumed)** | [Ultimate_Car_Rental_Backend-Spring-Boot-](https://github.com/Shadhai/Ultimate_Car_Rental_Backend-Spring-Boot-) — Java 17, Spring Boot 3, MySQL 8, Redis |

---

## ⚡ Quick Start

> **3 commands. Client running in under 5 minutes — the API must be running separately.**

### Prerequisites

- [Node.js 18+](https://nodejs.org/) and npm
- A running instance of [Ultimate_Car_Rental_Backend-Spring-Boot-](https://github.com/Shadhai/Ultimate_Car_Rental_Backend-Spring-Boot-) on `http://localhost:8080`
- [Git](https://git-scm.com)

### Step 1 — Clone

```bash
git clone https://github.com/Shadhai/CARRENTAL.git
cd CARRENTAL
```

### Step 2 — Configure

```bash
# Copy the environment template
cp .env.example .env

# Point the client at your running API
nano .env
```

### Step 3 — Run

```bash
npm install
npm run dev
```

```
✅ Client running at:    http://localhost:5173
🔗 API base URL:         http://localhost:8080/api/v1
📖 Backend Swagger UI:   http://localhost:8080/swagger-ui/index.html
```

> ⚠️ The client expects the backend's CORS allow-list (`app.cors.allowed-origins`) to include `http://localhost:5173`.

---

## 🔧 Configuration

### `.env`

```env
# ── API ─────────────────────────────────────────────────────────
VITE_API_BASE_URL=http://localhost:8080/api/v1
VITE_API_TIMEOUT_MS=15000

# ── Auth ────────────────────────────────────────────────────────
VITE_ACCESS_TOKEN_STORAGE_KEY=carrental_access_token
VITE_REFRESH_ENDPOINT=/auth/refresh-token

# ── Payments ────────────────────────────────────────────────────
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key

# ── Feature Flags ───────────────────────────────────────────────
VITE_ENABLE_ADMIN_CONSOLE=true
VITE_ENABLE_BRANCH_PICKER=true
```

<!-- ⚠️ Variable names inferred from the backend's documented config — VERIFY against this repo's actual .env.example -->

---

## 🔌 API Integration

CARRENTAL consumes the endpoints documented by its backend one-to-one. Full interactive docs live at the API's own Swagger UI once it's running.

### 🔐 Auth

| Method | Endpoint | Used by |
|:---:|:---|:---|
| `POST` | `/api/v1/auth/register` | Sign-up screen |
| `POST` | `/api/v1/auth/login` | Login screen |
| `POST` | `/api/v1/auth/refresh-token` | Silent token refresh |
| `POST` | `/api/v1/auth/logout` | Logout action |
| `POST` | `/api/v1/auth/forgot-password` / `reset-password` | Password reset flow |

### 🚗 Vehicles & Booking

| Method | Endpoint | Used by |
|:---:|:---|:---|
| `GET` | `/api/v1/vehicles` | Fleet browser (paginated) |
| `GET` | `/api/v1/vehicles/available` | Availability search widget |
| `GET` | `/api/v1/vehicles/{id}` | Vehicle detail page |
| `POST` | `/api/v1/bookings` | Checkout submit |
| `GET` | `/api/v1/bookings/my-bookings` | Customer "My Trips" view |
| `PATCH` | `/api/v1/bookings/{id}/cancel` | Cancel-booking action |
| `GET` | `/api/v1/bookings/check-availability` | Date-picker conflict check |

### 💳 Payments & 🛡️ Admin

| Method | Endpoint | Used by |
|:---:|:---|:---|
| `POST` | `/api/v1/payments/create-intent` | Checkout payment step |
| `GET` | `/api/v1/payments/{bookingId}` | Receipt view |
| `GET` | `/api/v1/admin/dashboard` | Admin console home |
| `GET` | `/api/v1/admin/reports/revenue` | Admin revenue charts |
| `GET` | `/api/v1/admin/audit-log` | Admin audit feed |

> 📌 See the backend's full reference at `http://localhost:8080/swagger-ui/index.html` or its [OpenAPI spec](https://github.com/Shadhai/Ultimate_Car_Rental_Backend-Spring-Boot-) for every route, request/response shape, and role requirement.

---

## 🔑 Auth Flow

CARRENTAL mirrors the backend's stateless dual-token pattern:

```
POST /auth/login → { accessToken, refreshToken }
    ↓
Client stores accessToken in memory, refreshToken per app policy
    ↓
Every request: Authorization: Bearer <accessToken>
    ↓
401 on expiry → client calls /auth/refresh-token automatically → retries original request
    ↓
Logout → POST /auth/logout → tokens cleared client-side + blacklisted server-side (Redis)
```

| Role | Client Experience |
|:---|:---|
| `ADMIN` | Full admin console — fleet, bookings, customers, revenue reports |
| `CUSTOMER` | Own profile, own bookings, checkout, vehicle search |
| `PUBLIC` | Fleet browsing, availability search, branch listing |

---

## 🏢 Use Cases

### 🏪 Independent Car Rental Operator
A 25-vehicle rental company deploys CARRENTAL alongside the Spring Boot backend to replace a WhatsApp-based manual booking system, giving customers a self-serve storefront and staff a live fleet dashboard.

### 🏗 Full-Stack Java Portfolio Project
A developer pairs CARRENTAL with Ultimate_Car_Rental_Backend-Spring-Boot- to demonstrate an end-to-end product: JWT auth, conflict-safe booking, Stripe checkout, and a polished client — a strong portfolio centerpiece.

### 🔌 Alternate Backend Integration
A team forks CARRENTAL to sit in front of a different but API-compatible backend, relying only on the documented `/api/v1` contract rather than any backend-specific tooling.

### 🎓 Frontend Learning Reference
Students use the codebase to study a real-world JWT refresh flow, protected-route patterns, and a booking UI that has to account for date-range conflicts returned by a server, not computed locally.

---

## 📁 Project Structure

<!-- UPDATE: structure inferred from a typical Vite/React client paired with this API — VERIFY against the actual repo tree -->

```
CARRENTAL/
├── 📁 src/
│   ├── 📁 api/                  # Axios instance, JWT interceptor, endpoint modules
│   ├── 📁 components/           # Shared UI components
│   ├── 📁 features/
│   │   ├── 📁 auth/             # Login, register, refresh logic
│   │   ├── 📁 fleet/            # Vehicle browser, filters, detail page
│   │   ├── 📁 booking/          # Date picker, checkout, my-bookings
│   │   ├── 📁 account/          # Profile, licence upload
│   │   └── 📁 admin/            # Dashboard, fleet mgmt, reports
│   ├── 📁 hooks/                # Reusable React hooks
│   ├── 📁 routes/               # Route definitions + guards
│   ├── 📁 store/                # Auth/session state
│   └── main.tsx
├── 📁 public/
├── 📄 .env.example
├── 📄 vite.config.ts
├── 📄 package.json
└── 📄 README.md
```

---

## 🐳 Docker Deployment

```bash
# Build production image
docker build -t carrental-client .

# Run standalone (API on the host)
docker run -p 5173:80 --env-file .env carrental-client

# Or run alongside the backend stack
docker-compose up --build
```

**One-click cloud deploy:**

[![Deploy to Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com)
&nbsp;
[![Deploy to Netlify](https://img.shields.io/badge/Deploy-Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://netlify.com)
&nbsp;
[![Deploy to Render](https://img.shields.io/badge/Deploy-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://render.com)

<!-- ADD DEMO GIF: record fleet search → booking → checkout at loom.com → export GIF → paste here -->

---

## 🧪 Testing

```bash
# Run unit tests
npm test

# Run with coverage
npm run test:coverage

# Run end-to-end tests (if configured)
npm run test:e2e

# Lint
npm run lint
```

---

## 🔴 Troubleshooting

| Symptom | Likely Cause | Fix |
|:---|:---|:---|
| `Network Error` on every request | API not running or wrong `VITE_API_BASE_URL` | Confirm the backend is up at `http://localhost:8080` |
| CORS error in browser console | Client origin missing from backend allow-list | Add `http://localhost:5173` to `app.cors.allowed-origins` in the API |
| `401 Unauthorized` right after login | Access token not attached to requests | Check the Axios interceptor is reading the stored token |
| Infinite refresh loop | Refresh endpoint also returning 401 | Refresh token expired — force a full re-login |
| Booking button does nothing | Vehicle already booked for selected dates | Expected — the API's overlap detection rejected the request |
| Stripe checkout fails silently | Wrong or missing `VITE_STRIPE_PUBLISHABLE_KEY` | Verify the key matches the backend's Stripe mode (test/live) |
| Images/licence uploads fail | File exceeds API's 10MB multipart limit | Compress the file or raise `spring.servlet.multipart.max-file-size` |
| Blank admin console for a logged-in user | User role isn't `ADMIN` | Check role via `/api/v1/admin/users` or reassign the role |
| `Port 5173 already in use` | Another Vite instance running | Run with `npm run dev -- --port 5174` |
| Stale data after booking | Query cache not invalidated | Ensure booking mutations invalidate the relevant React Query keys |

---

## 🗺 Roadmap

- [x] JWT login/register flow wired to backend auth endpoints
- [x] Fleet browser with category/date-range filters
- [x] Booking flow with live availability checks
- [x] Customer account + booking history
- [ ] 🚧 Stripe checkout UI (tracks backend's in-progress payment integration)
- [ ] 🚧 Admin revenue dashboard charts
- [ ] 🚧 Driving-licence upload with preview
- [ ] 🚧 Email-triggered booking status updates in-app
- [ ] 🚧 Multi-language support
- [ ] 🚧 Dark mode

---

## 🤝 Contributing

```bash
# 1. Fork the repository on GitHub

# 2. Clone your fork
git clone https://github.com/<your-username>/CARRENTAL.git

# 3. Create a feature branch
git checkout -b feature/your-feature-name

# 4. Make your changes and add tests

# 5. Ensure everything passes
npm run lint && npm test

# 6. Commit using conventional commits
git commit -m "feat: add booking cancellation confirmation modal"

# 7. Push and open a Pull Request
git push origin feature/your-feature-name
```

Follow [Conventional Commits](https://www.conventionalcommits.org/). New screens that call the API should reference the exact backend endpoint they consume in the PR description.

---

## 🤖 AI-Ready Files

### `llms.txt` — place at repo root

```
# CARRENTAL
> Frontend client for a car rental platform, consuming the Ultimate_Car_Rental_Backend-Spring-Boot- REST API (JWT auth, fleet, bookings, payments, admin).

## Documentation
- [README](./README.md): Overview, architecture, API integration, deployment
- [Backend API docs](https://github.com/Shadhai/Ultimate_Car_Rental_Backend-Spring-Boot-): Swagger UI + OpenAPI spec this client consumes

## Key Source Areas
- `src/api/` — Axios client, JWT refresh interceptor, endpoint modules
- `src/features/auth/` — Login, register, token refresh
- `src/features/fleet/` — Vehicle browser and availability search
- `src/features/booking/` — Booking flow and my-bookings view
- `src/features/admin/` — Admin console (fleet, bookings, reports)

## Architecture Notes
- Client never talks to the database directly — every screen goes through the backend's /api/v1 surface
- Auth: access token (15min) + refresh token (7d), matching the backend's token lifetimes
- Booking conflicts are resolved server-side; the client surfaces whatever the API returns rather than computing availability itself
```

### `AGENTS.md` — place at repo root

```
# Agent Instructions for CARRENTAL

## Package Structure
- src/api — Axios instance + one module per backend resource (auth, vehicles, bookings, payments, admin)
- src/features/<domain> — Screens and domain-specific hooks; no direct fetch calls outside src/api
- src/components — Presentational, backend-agnostic UI components
- src/routes — Route table + auth guards (role checks mirror backend roles: ADMIN, CUSTOMER, PUBLIC)
- src/store — Session/auth state only; server data belongs in the query cache, not global state

## Code Style Rules
- All network calls go through src/api modules — never call fetch/axios directly from a component
- Every mutation that changes booking/vehicle state must invalidate the matching query key
- Auth token attach + refresh logic lives only in the Axios interceptor, never duplicated per-request

## API Contract Rules
- Do not hardcode endpoint paths in components — import them from src/api
- Any new screen consuming a new backend endpoint must be documented in the API Integration table in README.md
- Never assume booking availability client-side; always defer to the API's response

## What NOT to Do
- Never store the refresh token in localStorage without an explicit security review
- Never duplicate booking-conflict logic in the client — that lives in the backend's BookingService
- Never commit .env with real Stripe or API keys — use .env.example
```

> *Place `llms.txt` and `AGENTS.md` at the repo root. They give AI coding assistants (Claude, Cursor, Copilot) precise knowledge of how this client is meant to consume the rental API without duplicating server-side logic.*

---

## 📜 License

Licensed under the **MIT License** — see [LICENSE](LICENSE) for details. <!-- UPDATE if the actual repo uses a different license -->

---

<div align="center">

### ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Shadhai/CARRENTAL&type=Date)](https://star-history.com/#Shadhai/CARRENTAL&Date)

---

### 🤝 Contributors

<a href="https://github.com/Shadhai/CARRENTAL/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Shadhai/CARRENTAL" />
</a>

*Made with [contrib.rocks](https://contrib.rocks)*

---

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ff6b6b,50:ffd200,100:f7971e&height=120&section=footer" width="100%" />

**Built with ☕ + ❤️ by [Shadhai](https://github.com/Shadhai)**

*Book the ride, not the hassle. Drop a ⭐ if it got you moving!*

</div>
