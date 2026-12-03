<div align="center">

# 🛒 Pick & Go

**A quick-commerce grocery platform for a single store in Rohtak, Haryana**
Customer mobile app · Store admin dashboard · Payments-ready backend

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?logo=razorpay&logoColor=white)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

![Pick & Go customer app](screenshots/customer-overview.png)

> **Showcase repository.** This repo contains documentation, screenshots and demos only. The application source code is private.
> Screenshots use demo data.

</div>

## Contents
[Overview](#overview) · [Demo](#demo) · [Screenshots](#screenshots) · [Features](#features) · [Architecture](#architecture) · [Tech stack](#tech-stack) · [Engineering challenges](#engineering-challenges) · [Project at a glance](#project-at-a-glance) · [Roadmap](#roadmap) · [Contact](#contact)

## Overview
Pick & Go lets people in one neighbourhood order groceries from a local store and get them delivered within a 3 km radius. It has three parts that work together:

| Part | Who uses it | What it does |
|---|---|---|
| **Customer app** (Flutter, Android) | Shoppers | Browse, search, build a cart, pay, and track the order |
| **Admin dashboard** (React) | Owner, store manager, delivery staff | Run orders, catalogue, stock, coupons, staff and reports |
| **Backend API** (NestJS + PostgreSQL) | Both apps | Pricing, inventory, payments, order lifecycle and security |

**Status:** pre-launch, with the core product complete. Payments run against Razorpay test mode.

## Demo

| Customer app walkthrough | Admin dashboard tour |
|:---:|:---:|
| ![Customer app demo](demo/customer-app-demo.gif) | ![Admin dashboard demo](demo/admin-dashboard-demo.gif) |

▶ [Watch the full customer app screen recording (WebM, about 2.5 MB)](demo/customer-app-demo.webm)

## Screenshots

### Customer app
| Home | Categories | Pack sizes |
|:---:|:---:|:---:|
| <img src="screenshots/customer-home.png" width="250"> | <img src="screenshots/customer-categories.png" width="250"> | <img src="screenshots/customer-pack-sizes.png" width="250"> |
| **Search** | **Cart** | **Checkout** |
| <img src="screenshots/customer-search.png" width="250"> | <img src="screenshots/customer-cart.png" width="250"> | <img src="screenshots/customer-checkout.png" width="250"> |
| **Orders** | **Live order tracking** | **Account** |
| <img src="screenshots/customer-orders.png" width="250"> | <img src="screenshots/customer-order-tracking.png" width="250"> | <img src="screenshots/customer-account.png" width="250"> |

### Admin dashboard
| | |
|:---:|:---:|
| **Live orders** | **Products and photos** |
| ![Live orders](screenshots/admin-orders.png) | ![Products](screenshots/admin-products.png) |
| **Sales reports** | **Stock and low-stock alerts** |
| ![Sales reports](screenshots/admin-reports.png) | ![Stock](screenshots/admin-stock.png) |
| **Coupons** | **Payments reconciliation** |
| ![Coupons](screenshots/admin-coupons.png) | ![Payments](screenshots/admin-payments.png) |
| **Staff and roles** | **Store settings** |
| ![Staff](screenshots/admin-staff.png) | ![Settings](screenshots/admin-settings.png) |
| **Categories** | **Staff sign-in (phone OTP)** |
| ![Categories](screenshots/admin-categories.png) | ![Login](screenshots/admin-login.png) |

## Features

### 📱 Customer app
- Phone-OTP login
- Quick-commerce home with banners, categories and best sellers
- Typo-tolerant search with Hindi and English synonyms, plus suggestions
- Product pages with pack sizes, discounts, ratings and similar items
- Cart with a **server-side price quote**, coupons and a free-delivery progress hint
- Cash on delivery or in-app online payment (UPI and cards)
- Order tracking with a cancel countdown, ratings and order again
- Saved addresses and a delete-account flow

### 🖥️ Admin dashboard
- **Live orders:** sound alert, then accept, reject, prepare, ready and cancel
- Delivery assignment and a separate view for delivery staff
- Product editor with WebP photo upload, pack sizes and pricing
- Stock adjustments with reasons, and low-stock alerts
- Bulk CSV import and export, with a dry-run preview
- Coupons (flat and percentage), staff management and role-based tabs
- Payment and refund reconciliation by day
- Sales reports: revenue, average order, top products and COD versus online

### ⚙️ Backend
- About 45 REST endpoints under `/api/v1`
- Roles: owner, store manager, delivery staff and customer
- Idempotent order creation and atomic inventory reservation
- Razorpay order creation, signature verification, webhooks and refunds
- Audit logs, per-IP rate limiting and settings that can change without a deploy
- Background jobs: expired reservations, pending refunds and account deletions

## Architecture

```mermaid
flowchart LR
    subgraph Clients
        C["Customer App<br/>Flutter / Android"]
        A["Admin Dashboard<br/>React + Vite"]
    end
    subgraph Backend["Backend: NestJS modular monolith"]
        API["REST API /api/v1"]
        DOM["Domain rules<br/>pricing, geofence,<br/>order state machine"]
        JOBS["Background jobs"]
    end
    C -->|HTTPS + JWT| API
    A -->|HTTPS + JWT| API
    C -->|Phone OTP| S["Supabase Auth"]
    A -->|Phone OTP| S
    API -->|Verify JWT| S
    API --> DOM
    API --> DB[("PostgreSQL 16<br/>23 tables")]
    JOBS --> DB
    API -->|Orders, refunds| R["Razorpay"]
    R -->|Signed webhooks| API
```

**Order lifecycle**

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT: online order
    [*] --> PLACED: cash on delivery
    PENDING_PAYMENT --> PLACED: payment verified
    PLACED --> ACCEPTED
    PLACED --> REJECTED
    PLACED --> CANCELLED
    PENDING_PAYMENT --> CANCELLED
    ACCEPTED --> PREPARING
    PREPARING --> READY_FOR_PICKUP
    READY_FOR_PICKUP --> OUT_FOR_DELIVERY
    OUT_FOR_DELIVERY --> DELIVERED
    OUT_FOR_DELIVERY --> DELIVERY_FAILED
    ACCEPTED --> CANCELLED
    PREPARING --> CANCELLED
```

## Tech stack

| Layer | Technology |
|---|---|
| Mobile app | Flutter, Provider, secure token storage, Razorpay Checkout |
| Admin web | React 19, Vite, TypeScript, Testing Library |
| Backend | NestJS, TypeScript, modular monolith with pure domain modules |
| Database | PostgreSQL 16 with SQL migrations (orders, inventory movements, payments, refunds, coupons, reviews, audit logs) |
| Auth | Supabase phone OTP, JWT, roles read from the database |
| Payments | Razorpay (test mode) with COD fallback |
| Quality | Vitest (unit, DB integration, HTTP end-to-end), Flutter tests, GitHub Actions CI |
| Tooling | pnpm workspaces monorepo |

## Engineering challenges

| Challenge | How it was solved |
|---|---|
| **Money must never drift** | All amounts are integer paise. Pricing is a pure, unit-tested function, and the client never sends prices. The server recomputes everything. |
| **Never oversell stock** | Stock is reserved atomically at checkout, then committed or released depending on the payment outcome. Every change is logged as an inventory movement, and a job releases expired reservations. |
| **Double taps and retries** | Order creation takes an idempotency key, so a retry cannot create a second order or charge. |
| **Trusting payments safely** | The app never decides a payment succeeded. The server verifies the Razorpay signature and fetches the real payment before confirming. Webhooks are idempotent and refunds are reconciled. |
| **Serviceability** | A Haversine geofence checks the delivery radius around the store before an order is accepted. |
| **Valid order flow** | An explicit state machine and a cancellation window reject invalid transitions. |
| **Search that forgives** | Typo tolerance plus a synonym table (Hindi and English) gives useful results without an external search service. |
| **Safe by default** | Live Razorpay keys are blocked at startup. Secrets are never committed, and rate limiting and audit logs are built in. |

## Project at a glance

| | |
|---|---|
| Apps | 3 (mobile, web admin, API) |
| REST endpoints | about 45 |
| Database | 23 tables, 4 migrations |
| User roles | 4 |
| Delivery radius | 3 km, geofenced |
| Test layers | unit, DB integration and HTTP end-to-end |

## Roadmap
- Real-device UPI and card verification, and Razorpay webhooks over public HTTPS
- Push notifications (FCM)
- Map pin picker for addresses
- Row-level security policies and Swagger API docs
- Production deployment

## Contact
I build full-stack products like this end to end: mobile, web, backend and payments.
Available for freelance work. Message me through my GitHub profile or Upwork.

---
<sub>© Pick & Go. Source code is proprietary and not part of this repository.</sub>
