# Pick & Go — Project Showcase

Quick-commerce grocery delivery platform for a single store in Rohtak, Haryana: a customer mobile app, a store admin dashboard and a backend API.

> This repository is a public showcase only. The source code is private.

**Status:** pre-launch, core features complete. Payments run against Razorpay test mode.

## Demo
- Screenshots: _add to `/screenshots`_
- Demo video: _add link_
- Live website: _add link_

## Architecture

```mermaid
flowchart LR
    C[Customer App<br/>Flutter / Android] -->|REST /api/v1| B[Backend API<br/>NestJS]
    A[Admin Dashboard<br/>React + Vite] -->|REST /api/v1| B
    B --> D[(PostgreSQL 16)]
    B --> R[Razorpay<br/>payments, refunds, webhooks]
    C -->|Phone OTP| S[Supabase Auth]
    A --> S
    B -->|JWT verification| S
```

## Technology stack
| Layer | Technology |
|---|---|
| Customer app | Flutter (Android first) |
| Admin dashboard | React, Vite, TypeScript |
| Backend | NestJS (modular monolith), TypeScript |
| Database | PostgreSQL 16 (23 tables, 4 migrations) |
| Auth | Supabase phone OTP and JWT, role-based access |
| Payments | Razorpay (UPI/cards) and cash on delivery |
| Testing and CI | Vitest, Flutter tests, GitHub Actions |
| Monorepo | pnpm workspaces |

## Features

**Customer app**
- Phone-OTP login
- Quick-commerce home, categories and product pages with pack sizes
- Typo-tolerant search with Hindi/English synonyms
- Cart with server-side price quote and coupons
- COD and in-app Razorpay checkout
- Order tracking with cancel countdown, ratings and order again
- Account management with delete-account flow

**Admin dashboard**
- Live orders with sound alerts; accept, reject, prepare, ready and cancel
- Delivery staff assignment
- Product editor with WebP photo upload
- Inventory adjustments and CSV import/export
- Coupons, staff management and settings
- Payments and refunds reconciliation
- Sales reports

**Backend**
- About 45 REST endpoints
- Idempotent order creation
- Atomic inventory reserve, commit and release
- Razorpay verify, webhook and refunds with signature checks
- Roles: owner, store manager, delivery staff, customer
- Audit logs and per-IP rate limiting
- Background jobs for expired reservations, pending refunds and account deletions

## Engineering challenges
- **Money correctness:** all pricing is calculated in paise with pure, unit-tested domain rules, so there is no floating-point drift.
- **No overselling:** stock is reserved atomically at checkout and committed or released on payment outcome, with a movement log and a job that expires stale reservations.
- **Reliable payments:** webhook idempotency, signature verification and refund reconciliation handle retries and duplicate events safely.
- **Delivery zone:** Haversine geofence checks that an address is serviceable.
- **Order lifecycle:** an explicit state machine with a cancellation window prevents invalid transitions.
- **Local search:** a synonym table gives Hindi/English and typo-tolerant search without an external search service.
- **Safety:** live Razorpay keys are blocked at startup, and secrets are never committed.

## Roadmap
Real-device UPI/card verification, push notifications (FCM), map pin picker, row-level security policies, API docs (Swagger) and production deployment.

## Contact
Open to freelance work. Reach out via my GitHub profile or Upwork.
