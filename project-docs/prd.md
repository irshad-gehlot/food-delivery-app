# Product Requirements Document — Food Delivery App (MVP)

| | |
|---|---|
| **Status** | Draft v0.2 — open questions resolved, awaiting approval |
| **Version** | 0.2 |
| **Inspiration** | Zomato (web) |

## 1. Purpose & Background

A browser-based food delivery web app where customers browse seeded restaurants, order food and track the order, and restaurant owners manage their menu and incoming orders. This release is a bare-minimum MVP. A mobile app is explicitly deferred until the web app launches successfully.

## 2. Goals & Non-Goals

### Goals
- Customer can sign up, find a restaurant, build a cart, place an order and see its status.
- Restaurant owner can manage their (seeded) restaurant's profile, menu and order flow.
- Clean, layered, maintainable codebase (MVC, services layer, Next.js API routes).

### Non-Goals (out of MVP)
- Mobile apps (iOS/Android)
- Real payment gateway integration (MVP: Cash on Delivery, with payment abstraction in place)
- Delivery-partner app, live GPS tracking, route optimisation
- Ratings/reviews, coupons/promotions, loyalty, wallet
- Push/SMS notifications, multi-language, multi-city logistics
- Social login (can be added later via the auth provider)
- Admin role, restaurant onboarding/approval (restaurants are seeded)
- Currencies other than INR

## 3. Users & Roles

| Role | Description |
|---|---|
| **Customer** | Browses, orders, tracks orders |
| **Owner** | Manages their seeded restaurant, menu, and order status |

*Decisions:* only two roles. Restaurants are **seeded** by a seed script, and each is linked to a seeded Owner account (created in Supabase Auth and linked to the restaurant by email). Self-signup creates **Customers only**. Delivery is simulated: the owner moves orders through the statuses to "Delivered". No delivery-partner role in MVP.

## 4. Functional Requirements

Priority: **P0** = must for MVP, **P1** = should if time permits.

### 4.1 Authentication & Accounts
- FR-1 (P0) Sign up / log in / log out with email + password (via external auth provider).
- FR-2 (P0) Public signup creates Customer accounts. Owner accounts are seeded and log in through the same login page; role is stored in our DB.
- FR-3 (P0) Protected routes and APIs; role-based access control.
- FR-4 (P0) Password reset via email (provider-handled).
- FR-5 (P1) Customer can edit profile (name, phone) and manage saved delivery addresses.

### 4.2 Restaurant Discovery (Customer)
- FR-6 (P0) Home page lists active restaurants (name, image, cuisine, rating placeholder, delivery time estimate, min order), with closed ones marked.
- FR-7 (P0) Search by restaurant name / cuisine / dish name.
- FR-8 (P0) Filter by cuisine and veg-only; sort by name or delivery time.
- FR-9 (P0) Pagination (or infinite scroll) of results.
- FR-10 (P0) Restaurant detail page with menu grouped by category.

### 4.3 Cart & Checkout
- FR-11 (P0) Add / remove / change quantity of items; cart persisted per user (server-side) so it survives refresh.
- FR-12 (P0) Cart contains items from one restaurant only; adding from another prompts to clear the cart.
- FR-13 (P0) Price summary: subtotal, delivery fee, taxes, total — computed server-side.
- FR-14 (P0) Checkout: choose/enter delivery address, optional order note, payment method (Cash on Delivery).
- FR-15 (P0) Place order → creates order with a price snapshot (item names and prices at order time).

### 4.4 Orders (Customer)
- FR-16 (P0) Order confirmation page.
- FR-17 (P0) Order history list and order detail page.
- FR-18 (P0) Order status tracking: `PLACED → ACCEPTED → PREPARING → OUT_FOR_DELIVERY → DELIVERED`, plus `REJECTED` / `CANCELLED`. Status refreshed by polling (every ~10s) in MVP.
- FR-19 (P0) Customer can cancel while status is `PLACED`.

### 4.5 Restaurant Owner Dashboard
- FR-20 (P0) Edit own restaurant profile (name, description, cuisine, image, address, min order, delivery fee). Creation is not available: restaurants are seeded.
- FR-21 (P0) CRUD for menu categories and items (name, description, price, veg flag, image, availability toggle).
- FR-22 (P0) View incoming orders; accept/reject; advance status through the lifecycle.
- FR-23 (P0) Toggle restaurant open/closed.
- FR-24 (P1) Basic order history filter by status/date.

### 4.6 Seed Data
- FR-25 (P0) A seed script creates sample restaurants with categories, menu items and images, plus Owner accounts (in Supabase Auth and MongoDB) linked to each restaurant. Re-runnable (idempotent).

### 4.7 Images
- FR-27 (P0) Owners can upload images for their restaurant and menu items. Images are hosted on **Cloudinary** (free tier: ~25 credits/month of storage and bandwidth, built-in CDN and on-the-fly resizing). Uploads are signed server-side; only the resulting URL is stored in MongoDB. Seed data uses the same host.
  - *Alternatives:* Supabase Storage (1 GB free, same account as auth), Vercel Blob (small free quota, tied to Vercel), ImgBB (free but no transformations, weaker for production).

## 5. Non-Functional Requirements

| Area | Requirement |
|---|---|
| **Performance** | Listing/detail pages < 2s on a typical broadband connection (p95); API p95 < 500ms; DB indexes on search/filter fields |
| **Security** | HTTPS only; JWT verified server-side on every protected API; RBAC and ownership checks in the service layer; input validation (Zod) on every API; no secrets in client bundle; rate limiting on auth/order endpoints; OWASP Top 10 mitigations (XSS, injection, CSRF) |
| **Reliability** | Order creation is atomic (transaction or equivalent); consistent error responses; graceful handling of DB/auth outages |
| **Scalability** | Stateless API (horizontally scalable); MongoDB Atlas free tier acceptable for MVP; pagination on all lists |
| **Usability** | Responsive (mobile-first browser layout, ≥ 360px up to desktop); loading, empty and error states on every screen |
| **Accessibility** | WCAG 2.1 AA target: keyboard navigation, labels, contrast (shadcn/Radix supports this) |
| **Compatibility** | Latest two versions of Chrome, Edge, Firefox, Safari |
| **Maintainability** | TypeScript strict mode; ESLint + Prettier; layered architecture; unit tests for services, API tests for routes; ≥ 70% coverage on the service layer |
| **Observability** | Structured server logging with request IDs; error tracking hook (e.g., Sentry, optional) |
| **Privacy** | Collect minimum PII (name, email, phone, address); account deletion path is post-MVP but data model must allow it |

## 6. Technology Stack (fixed by requirements)

| Concern | Choice |
|---|---|
| Language | TypeScript (strict) everywhere |
| Framework | Next.js (App Router) |
| Styling / UI | Tailwind CSS + shadcn/ui |
| Database | MongoDB (MongoDB Atlas), accessed via Mongoose |
| Authentication | **Supabase Auth** (recommended) — see `auth-setup.md`. Alternative: Firebase Auth |
| Validation | Zod |
| Client data fetching | TanStack Query (or SWR) |
| Testing | Vitest + React Testing Library; Playwright for a few E2E flows |
| Image hosting | Cloudinary (free tier) |
| Currency / payment | INR; Cash on Delivery only |
| Hosting (suggested) | Vercel + MongoDB Atlas |

**Why Supabase Auth:** free tier, email/password out of the box, standard JWTs we can verify in Next.js without taking on Supabase's database (data stays in MongoDB), simple dashboard setup.

### 6.1 Architectural Rules (from requirements)
- **MVC:** Models (Mongoose schemas/repositories) · Views (React UI components/pages) · Controllers (Next.js route handlers in `/app/api`, thin).
- **All business logic lives in the services layer** (`/src/services`). Route handlers only parse/validate input, call a service, and shape the response.
- **All UI logic lives in UI components** (and their hooks); no business rules in pages beyond composition.
- **All APIs live under `/app/api`** following Next.js route-handler conventions.
- Apply SOLID, dependency inversion for services/repositories, and clear module boundaries.

## 7. Architecture Review — Components You May Have Missed

1. **Authorization (RBAC + ownership checks)** — authentication alone is not enough; owners must only touch their own restaurant/orders.
2. **Auth ↔ DB user mapping** — the auth provider ID stored on a MongoDB `User` document (role lives in our DB).
3. **Input validation layer** (Zod) shared between client forms and API.
4. **Centralised error handling** and a consistent API error/response format.
5. **Server-side price calculation** — never trust client prices.
6. **Order state machine** — validated status transitions per role.
7. **Price snapshotting** in orders so menu edits don't alter history.
8. **Image storage/CDN** (Cloudinary chosen).
9. **Search** — start with MongoDB text indexes; revisit with Atlas Search later.
10. **Rate limiting & basic abuse protection.**
11. **Real-time updates** — polling now; SSE/WebSocket later.
12. **Payments abstraction** — interface so Razorpay/Stripe can replace COD later.
13. **Notifications abstraction** — email now optional, SMS/push later.
14. **Configuration & secrets management** — typed env validation, `.env.example`, no secrets in git.
15. **Database seeding & migrations** — seed script for admin, sample restaurants and menus.
16. **Logging, monitoring, health-check endpoint.**
17. **CI/CD** — lint, typecheck, test on every PR; preview deployments.
18. **Geolocation/service area** — MVP uses a simple city/pincode text match; no maps.
19. **Legal pages** — terms and privacy policy stubs.
20. **Backups** — Atlas free tier has limited backups; note the risk.

## 8. Data Model (high level)

- **User**: authId, email, name, phone, role, addresses[]
- **Restaurant**: ownerId, name, description, cuisines[], image, address, isOpen, minOrder, deliveryFee, avgDeliveryMins
- **MenuCategory**: restaurantId, name, sortOrder
- **MenuItem**: restaurantId, categoryId, name, description, price, isVeg, image, isAvailable
- **Cart**: userId, restaurantId, items[{menuItemId, qty}]
- **Order**: customerId, restaurantId, items[snapshot], address, totals, paymentMethod, status, statusHistory[], createdAt

(Detailed schemas, indexes and diagrams go in the architecture document.)

## 9. Key User Flows

1. **Customer order:** Sign up → browse/search → open restaurant → add to cart → checkout (address, COD) → place order → track status → delivered.
2. **Owner:** Log in with seeded account → edit restaurant and menu (with image upload) → receive order → accept → preparing → out for delivery → delivered.

## 10. Project Scaffolding Guide (greenfield → final product)

Starting from an empty folder. This becomes the first user story.

1. **Prerequisites:** Node.js LTS (≥ 20), Git, VS Code, accounts for Supabase, MongoDB Atlas and Vercel (see `auth-setup.md`).
2. **Create the app:**
   `npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"`
3. **Add shadcn/ui:** `npx shadcn@latest init`, then add components as needed (button, input, card, dialog, form, select, badge, toast, skeleton…).
4. **Install dependencies:** `mongoose zod @supabase/supabase-js @supabase/ssr @tanstack/react-query` and dev: `vitest @testing-library/react prettier` (+ `playwright`).
5. **Folder structure:**
   ```
   src/
     app/
       (public)/ (customer)/ (owner)/ (admin)/   # route groups = Views
       api/                                      # Controllers (route handlers)
     components/        # UI components (+ ui/ from shadcn)
     hooks/             # UI logic hooks
     services/          # business logic (auth, restaurant, menu, cart, order…)
     repositories/      # data access (Mongoose queries)
     models/            # Mongoose schemas (Models)
     lib/               # db connection, auth helpers, env, logger, errors
     validators/        # Zod schemas
     types/
   scripts/             # seed script
   tests/
   ```
6. **Config:** `.env.local` + `.env.example`; typed env loader (Zod); MongoDB connection singleton (cached across hot reloads).
7. **Tooling:** strict `tsconfig`, ESLint, Prettier, Husky + lint-staged (optional), Vitest config, npm scripts (`dev`, `build`, `lint`, `typecheck`, `test`, `seed`).
8. **Baseline:** health endpoint `/api/health`, global error format, auth middleware, layout with header, one working vertical slice to prove the layers.
9. **CI:** GitHub Actions running lint, typecheck, test, build.
10. **Deploy:** connect repo to Vercel, add env vars, Atlas network access allowed for Vercel.
11. **Build order:** follows the epics defined in the user stories (Step 2).

## 11. Release Plan

1. Scaffolding and foundation
2. Auth and users
3. Seed data and image hosting
4. Owner: restaurant and menu management
5. Discovery
6. Cart and checkout
7. Order lifecycle
8. Hardening, testing, deployment

## 12. Success Metrics (MVP)

- End-to-end order flow works on all supported browsers.
- Zero P0 defects at release; Lighthouse performance ≥ 80 and accessibility ≥ 90 on key pages.
- Service-layer test coverage ≥ 70%.

## 13. Assumptions, Risks & Open Questions

**Resolved decisions:** Supabase Auth; roles Customer and Owner with seeded restaurants (and seeded owners); COD only; INR; Cloudinary for images; docs in `project-docs/` at the repo root.

**Assumptions:** single country; delivery fee is flat per restaurant; tax is a fixed percentage (5% GST, configurable); delivery simulated by the owner.

**Risks:** MongoDB transactions need a replica set (Atlas provides one); free-tier limits (Atlas M0, Cloudinary credits); scope creep toward Zomato's full feature set.

**Open questions:** none.

---
**Next step:** on your approval of this PRD, I will create the user stories (Step 2).
