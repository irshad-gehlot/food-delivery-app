# User Stories — Food Delivery App (MVP)

Derived from [prd.md](prd.md) (v0.2, approved). Stories are numbered in **execution order**; implement them one after another. Each story is a vertical slice that respects the layering rules: UI components → `/app/api` route handlers → `src/services` → `src/repositories`/`src/models`.

**Roles:** Customer, Owner. **Currency:** INR. **Payment:** Cash on Delivery.
**FR** references point to PRD functional requirements; **NFR** to the PRD non-functional section.

**Definition of Done (all stories):** acceptance criteria met; TypeScript strict, lint and typecheck pass; service-layer unit tests added; input validated with Zod; loading/empty/error states handled; responsive; no secrets committed.

## Execution Order Overview

| # | Story | Epic |
|---|---|---|
| 1 | Project scaffolding | E1 Foundation |
| 2 | Core backend infrastructure | E1 Foundation |
| 3 | CI pipeline and first deploy | E1 Foundation |
| 4 | Customer signup | E2 Auth |
| 5 | Login / logout | E2 Auth |
| 6 | Password reset | E2 Auth |
| 7 | Role-based route protection | E2 Auth |
| 8 | Domain models and seed script | E3 Seed Data & Images |
| 9 | Image upload service | E3 Seed Data & Images |
| 10 | Owner: edit restaurant profile | E4 Owner Management |
| 11 | Owner: manage menu categories | E4 Owner Management |
| 12 | Owner: manage menu items | E4 Owner Management |
| 13 | Owner: open/closed toggle | E4 Owner Management |
| 14 | Browse restaurants | E5 Discovery |
| 15 | Search, filter, sort | E5 Discovery |
| 16 | Restaurant detail and menu | E5 Discovery |
| 17 | Add to cart / edit cart | E6 Cart & Checkout |
| 18 | Single-restaurant cart rule | E6 Cart & Checkout |
| 19 | Server-side price summary | E6 Cart & Checkout |
| 20 | Delivery addresses | E6 Cart & Checkout |
| 21 | Checkout and place order (COD) | E6 Cart & Checkout |
| 22 | Order confirmation and history | E7 Order Lifecycle |
| 23 | Order tracking (polling) | E7 Order Lifecycle |
| 24 | Customer cancels order | E7 Order Lifecycle |
| 25 | Owner: incoming orders and accept/reject | E7 Order Lifecycle |
| 26 | Owner: advance order status | E7 Order Lifecycle |
| 27 | Customer profile (P1) | E8 Hardening |
| 28 | Rate limiting and security hardening | E8 Hardening |
| 29 | Observability and error handling polish | E8 Hardening |
| 30 | Accessibility and responsive pass | E8 Hardening |
| 31 | End-to-end tests | E8 Hardening |
| 32 | Production release | E8 Hardening |

---

## Epic E1 — Foundation

### Story 1 — Project scaffolding
**As a** developer, **I want** a clean, configured Next.js project, **so that** all later stories build on a consistent base.
**Acceptance criteria**
- Created with `create-next-app` (TypeScript, Tailwind, ESLint, App Router, `src/` dir, `@/*` alias); shadcn/ui initialised with base components (button, input, card, dialog, form, select, badge, sonner/toast, skeleton).
- Folder structure per PRD §10: `app/api`, `components`, `hooks`, `services`, `repositories`, `models`, `lib`, `validators`, `types`, `scripts`, `tests`.
- Dependencies installed: mongoose, zod, supabase-js and ssr, TanStack Query, Vitest, React Testing Library, Prettier.
- `tsconfig` strict; Prettier and ESLint configured; npm scripts `dev`, `build`, `lint`, `typecheck`, `test`, `seed`.
- Typed env loader (Zod) and `.env.example`; `.env.local` git-ignored.
- `/api/health` returns 200 and a sample page renders with the layout shell (header/footer).
- Supabase, Atlas and Cloudinary accounts created per `auth-setup.md` and values in `.env.local`.
- README explains how to run the project.

### Story 2 — Core backend infrastructure
**As a** developer, **I want** shared infrastructure (DB, errors, responses, logging), **so that** every API behaves consistently.
**Acceptance criteria**
- Cached MongoDB connection singleton (safe across hot reloads); verified against Atlas.
- Custom error classes (`ValidationError`, `NotFoundError`, `UnauthorizedError`, `ForbiddenError`, `ConflictError`) and one API error-handling wrapper producing a standard JSON error envelope.
- Standard success response helper; Zod request-validation helper.
- Structured logger with request IDs.
- Base repository pattern and a documented example service → repository → model slice with a unit test.

### Story 3 — CI pipeline and first deploy
**As a** developer, **I want** CI and a deployed skeleton, **so that** regressions are caught and deployment is proven early.
**Acceptance criteria**
- GitHub Actions run lint, typecheck, test and build on every PR.
- App deployed to Vercel with env vars; `/api/health` reachable on the deployed URL.
- Atlas network access allows the deployment; Supabase redirect URLs include the deployed URL.

---

## Epic E2 — Authentication & Authorization

### Story 4 — Customer signup *(FR-1, FR-2)*
**As a** visitor, **I want** to sign up with email and password, **so that** I can place orders.
**Acceptance criteria**
- Signup page with name, email, phone, password (validated client and server).
- Account created in Supabase Auth; a `User` document (role `CUSTOMER`, `authId`) created in MongoDB via `AuthService`.
- Duplicate email shows a friendly error; failure of one side doesn't leave an orphan (compensating cleanup).
- Public signup can never create an Owner.

### Story 5 — Login / logout *(FR-1)*
**As a** user, **I want** to log in and out, **so that** I can access my account securely.
**Acceptance criteria**
- Login page; session stored in secure cookies via `@supabase/ssr`; logout clears the session.
- Header shows the logged-in state and user menu; wrong credentials show a generic error.
- After login: Customers go to home, Owners go to the owner dashboard.
- `GET /api/me` returns the current user from MongoDB (with role).

### Story 6 — Password reset *(FR-4)*
**As a** user, **I want** to reset a forgotten password, **so that** I can regain access.
**Acceptance criteria**
- "Forgot password" sends the Supabase reset email; reset page lets the user set a new password; confirmation shown; no account-existence leak.

### Story 7 — Role-based route protection *(FR-3)*
**As the** system, **I want** protected pages and APIs, **so that** users only access what their role allows.
**Acceptance criteria**
- Next.js middleware protects customer/owner pages and redirects unauthenticated users to login (with return URL).
- A reusable `requireAuth(role)` guard verifies the JWT server-side in route handlers; returns 401/403 properly.
- Ownership-check helper in services (owner can only act on own restaurant); unit tests for guards.

---

## Epic E3 — Seed Data & Image Hosting

### Story 8 — Domain models and seed script *(FR-25)*
**As a** developer, **I want** the data models and seed data, **so that** the app has restaurants to show.
**Acceptance criteria**
- Mongoose models and indexes: User, Restaurant, MenuCategory, MenuItem, Cart, Order (per PRD §8), including text index for search.
- `npm run seed` is idempotent: creates ≥ 8 sample restaurants (varied cuisines, veg and non-veg) with categories, items (INR prices) and images, and Owner accounts in Supabase Auth and MongoDB linked to restaurants.
- Seed credentials documented in the README (dev only).

### Story 9 — Image upload service *(FR-27)*
**As an** owner, **I want** to upload images, **so that** my restaurant and dishes look good.
**Acceptance criteria**
- `ImageService` (behind an interface) with Cloudinary implementation; `POST /api/uploads/sign` returns a signed upload for Owners only.
- Reusable `ImageUploader` UI component with preview, type (jpg/png/webp) and size (≤ 2 MB) validation and error states.
- Only the resulting URL is stored; Next.js image config allows the Cloudinary domain.

---

## Epic E4 — Owner Restaurant Management

### Story 10 — Edit restaurant profile *(FR-20)*
**As an** owner, **I want** to edit my restaurant's details, **so that** customers see accurate info.
**Acceptance criteria**
- Owner dashboard shell with navigation (Profile, Menu, Orders).
- Form for name, description, cuisines, image, address, min order, delivery fee, avg delivery minutes; validated; success/error toasts.
- `GET/PUT /api/owner/restaurant`; an owner can only edit their own restaurant (tested).

### Story 11 — Manage menu categories *(FR-21)*
**As an** owner, **I want** to manage categories, **so that** the menu is organised.
**Acceptance criteria**
- Create, rename, reorder and delete categories; deleting a non-empty category is blocked with a clear message.

### Story 12 — Manage menu items *(FR-21)*
**As an** owner, **I want** to manage dishes, **so that** customers can order them.
**Acceptance criteria**
- Create, edit and delete items: name, description, price (INR, > 0), category, veg flag, image, availability toggle.
- Unavailable items remain in the menu but cannot be ordered; list is grouped by category.

### Story 13 — Open/closed toggle *(FR-23)*
**As an** owner, **I want** to toggle my restaurant open or closed, **so that** I only get orders when ready.
**Acceptance criteria**
- Toggle available on the dashboard; closed restaurants cannot receive new orders (enforced in the service).

---

## Epic E5 — Customer Discovery

### Story 14 — Browse restaurants *(FR-6, FR-9)*
**As a** customer, **I want** to see restaurants on the home page, **so that** I can pick where to order.
**Acceptance criteria**
- Home page (public) lists restaurants as cards: image, name, cuisines, delivery time, min order, closed badge.
- `GET /api/restaurants` paginated; skeleton loading, empty and error states.

### Story 15 — Search, filter, sort *(FR-7, FR-8)*
**As a** customer, **I want** to search and filter, **so that** I find food quickly.
**Acceptance criteria**
- Search by restaurant name, cuisine or dish name (debounced); filter by cuisine and veg-only; sort by name or delivery time.
- State reflected in URL query params; combinations work with pagination.

### Story 16 — Restaurant detail and menu *(FR-10)*
**As a** customer, **I want** to view a restaurant's menu, **so that** I can choose dishes.
**Acceptance criteria**
- Page shows restaurant info and menu grouped by category with veg indicator, price in ₹, and image; unavailable items are greyed out; closed restaurants show a banner.
- Unknown id shows a 404 page.

---

## Epic E6 — Cart & Checkout

### Story 17 — Add to cart and edit cart *(FR-11)*
**As a** customer, **I want** to add and adjust items in a cart, **so that** I can build my order.
**Acceptance criteria**
- Add, increment, decrement, remove; cart persisted server-side per user and available after refresh/login on another device.
- Login required: guests are redirected to login and returned to the item.
- Cart drawer/page and header item-count badge; optimistic UI updates.

### Story 18 — Single-restaurant cart rule *(FR-12)*
**As a** customer, **I want** to be warned when mixing restaurants, **so that** I don't lose my cart by accident.
**Acceptance criteria**
- Adding from a different restaurant shows a confirm dialog; confirming clears the old cart and adds the new item; cancelling changes nothing. Rule enforced in `CartService`.

### Story 19 — Server-side price summary *(FR-13)*
**As a** customer, **I want** to see exactly what I'll pay, **so that** there are no surprises.
**Acceptance criteria**
- `PricingService` computes subtotal, delivery fee, tax (5% configurable) and total from DB prices, never from client input; amounts handled in paise (integers) and displayed in ₹.
- Cart flags unavailable items and min-order shortfall; unit tests cover edge cases.

### Story 20 — Delivery addresses *(FR-14, FR-5)*
**As a** customer, **I want** to enter and save delivery addresses, **so that** checkout is fast.
**Acceptance criteria**
- Add, edit, delete and select an address (label, line 1, line 2, city, pincode, phone); validated; first address becomes default.

### Story 21 — Checkout and place order (COD) *(FR-14, FR-15)*
**As a** customer, **I want** to place my order with cash on delivery, **so that** food is on its way.
**Acceptance criteria**
- Checkout page: address selection, order note, COD payment (behind a `PaymentMethod` abstraction), final summary.
- `POST /api/orders` re-validates cart, restaurant open, item availability and min order; creates the order atomically with an item/price snapshot and `PLACED` status, then clears the cart.
- Double-submit is prevented (idempotency key or disabled button + server guard); errors show actionable messages.

---

## Epic E7 — Order Lifecycle

### Story 22 — Order confirmation and history *(FR-16, FR-17)*
**As a** customer, **I want** confirmation and a history of my orders, **so that** I can review them.
**Acceptance criteria**
- Confirmation page after placing; "My orders" list (paginated, newest first) and order detail with items, totals, address, status and timestamps. A customer can only see their own orders.

### Story 23 — Order tracking *(FR-18)*
**As a** customer, **I want** to see live status, **so that** I know when my food arrives.
**Acceptance criteria**
- Status timeline `PLACED → ACCEPTED → PREPARING → OUT_FOR_DELIVERY → DELIVERED` (and `REJECTED`/`CANCELLED`) on the order detail page; polls every ~10 s and stops at a terminal status; pauses when the tab is hidden.

### Story 24 — Customer cancels order *(FR-19)*
**As a** customer, **I want** to cancel before the restaurant accepts, **so that** I can change my mind.
**Acceptance criteria**
- Cancel button only while `PLACED`; confirmation dialog; service enforces the state machine and returns a clear error otherwise.

### Story 25 — Owner incoming orders and accept/reject *(FR-22)*
**As an** owner, **I want** to see new orders and accept or reject them, **so that** I control what I fulfil.
**Acceptance criteria**
- Orders page with tabs (New, In progress, Completed), auto-refresh (polling) and a new-order indicator; order detail shows items, note, address and customer phone.
- Accept or reject (with reason) available only on `PLACED` orders of the owner's restaurant.

### Story 26 — Owner advances order status *(FR-22)*
**As an** owner, **I want** to move an order through preparation and delivery, **so that** the customer sees progress.
**Acceptance criteria**
- Allowed transitions only: ACCEPTED→PREPARING→OUT_FOR_DELIVERY→DELIVERED; `statusHistory` records each change with timestamp; invalid transitions rejected (unit-tested state machine).

---

## Epic E8 — Hardening & Release

### Story 27 — Customer profile *(FR-5, P1)*
**As a** customer, **I want** to edit my name and phone, **so that** my details stay current.
**Acceptance criteria**
- Profile page to view and edit name and phone; address management reachable from here.

### Story 28 — Rate limiting and security hardening *(NFR Security)*
**As the** system, **I want** abuse protection, **so that** the app is safe to expose.
**Acceptance criteria**
- Rate limits on auth, order and upload endpoints; security headers (CSP, HSTS, etc.); every API verified for Zod validation and authz checks; dependency audit clean of high severity issues; secrets scan.

### Story 29 — Observability and error polish *(NFR Observability)*
**As a** developer, **I want** reliable logs and friendly errors, **so that** issues are diagnosable.
**Acceptance criteria**
- Global error boundary and 404/500 pages; consistent toasts for API errors; request-ID logging end to end; optional Sentry hook.

### Story 30 — Accessibility and responsive pass *(NFR Usability/Accessibility)*
**As a** user, **I want** the app usable on any device and with a keyboard, **so that** everyone can order.
**Acceptance criteria**
- Verified from 360 px to desktop; keyboard navigation, labels, focus states and contrast meet WCAG 2.1 AA; Lighthouse accessibility ≥ 90 on key pages.

### Story 31 — End-to-end tests
**As a** team, **I want** automated E2E tests, **so that** core flows don't break.
**Acceptance criteria**
- Playwright tests: signup → browse → cart → checkout → owner accepts → delivered; owner menu edit; cart restaurant-switch rule. Run in CI; service-layer coverage ≥ 70%.

### Story 32 — Production release
**As a** product owner, **I want** the MVP live, **so that** real users can use it.
**Acceptance criteria**
- Production env vars set; Supabase "Confirm email" enabled and production URLs configured; Atlas IP access tightened; production seed run; Lighthouse performance ≥ 80; terms and privacy stub pages linked in footer; smoke test of the full flow on production.

---

## Out of Scope (deferred)
Mobile app, online payments, ratings/reviews, coupons, delivery-partner role, live GPS, push/SMS, Admin role and restaurant onboarding.
