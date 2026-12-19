# Architecture Document — Food Delivery App (MVP)

| | |
|---|---|
| **Status** | Draft — awaiting approval |
| **Related** | [prd.md](prd.md), [user-stories.md](user-stories.md), [auth-setup.md](auth-setup.md) |

## 1. Architectural Goals & Constraints

- Browser-only web app; TypeScript (strict) end to end; Next.js App Router, Tailwind, shadcn/ui, MongoDB Atlas (Mongoose), Supabase Auth (auth only), Cloudinary (images), Zod.
- **MVC with strict layering:** Views (React components) → Controllers (`/app/api` route handlers) → Services (all business logic) → Repositories → Models (Mongoose).
- All business logic in the services layer; all UI logic in components/hooks; all APIs in `/app/api`.
- Stateless server, deployable on Vercel; free-tier friendly.
- Extensible seams for what is deferred: payments, notifications, real-time, search.

## 2. System Context

```mermaid
flowchart LR
  C[Customer browser] --> N
  O[Owner browser] --> N
  subgraph N[Next.js app on Vercel]
    V[Views: pages + components]
    A[API route handlers]
    S[Services]
    R[Repositories + Models]
    V -->|fetch| A --> S --> R
  end
  R --> M[(MongoDB Atlas)]
  N -->|verify JWT, sign-in, signup| SB[Supabase Auth]
  N -->|signed uploads| CL[Cloudinary]
  C -->|direct upload with signature| CL
```

## 3. Layered Architecture (MVC mapping)

| Layer | MVC role | Location | Responsibility | Must NOT |
|---|---|---|---|---|
| Views | View | `src/app/(...)/page.tsx`, `src/components`, `src/hooks` | Rendering, form state, client validation, calling APIs via a typed client, UI-only logic | Contain business rules or touch the DB |
| API handlers | Controller | `src/app/api/**/route.ts` | Auth guard, parse and validate input (Zod), call one service, map result/errors to HTTP | Contain business logic or Mongoose queries |
| Services | Business logic | `src/services` | Rules, orchestration, authorization (ownership), transactions, state machine, pricing | Know about HTTP (`Request`/`Response`) or React |
| Repositories | Data access | `src/repositories` | Queries/persistence behind interfaces | Contain business rules |
| Models | Model | `src/models` | Mongoose schemas, indexes, types | Contain logic beyond schema-level validation |
| Shared | | `src/lib`, `src/validators`, `src/types` | DB connection, env, logger, errors, Supabase clients, Zod schemas | |

**Dependency rule:** dependencies point inward only (View → API → Service → Repository → Model). Services depend on repository/provider **interfaces**, wired in a small composition root (`src/lib/container.ts`) → easy to unit test with fakes (Dependency Inversion).

### 3.1 Folder Structure

```
src/
  app/
    (public)/            # home, restaurant list/detail, login, signup, reset
    (customer)/          # cart, checkout, orders, profile
    (owner)/owner/       # dashboard: profile, menu, orders
    api/
      health/ me/ auth/ restaurants/ cart/ orders/ addresses/
      owner/{restaurant,categories,items,orders}/ uploads/sign/
    layout.tsx  error.tsx  not-found.tsx
  components/            # feature components + ui/ (shadcn)
  hooks/                 # useCart, useOrders, useDebounce, usePolling ...
  services/              # AuthService, RestaurantService, MenuService, CartService,
                         # PricingService, OrderService, AddressService, ImageService
  repositories/          # UserRepository, RestaurantRepository, ... (+ interfaces)
  models/                # user.model.ts, restaurant.model.ts ...
  validators/            # zod schemas shared by client and server
  lib/                   # db.ts, env.ts, logger.ts, errors.ts, api-handler.ts,
                         # supabase/{server,client,admin}.ts, container.ts, money.ts
  types/
  middleware.ts
scripts/seed.ts
tests/{unit,integration,e2e}
```

### 3.2 Design Patterns Used

| Pattern | Where |
|---|---|
| Repository | Data access isolation; swap or mock persistence |
| Service layer / Facade | One service per domain; handlers call a single method |
| Dependency Injection (composition root) | Wire services with repositories and providers |
| Strategy | `PaymentMethod` (COD now; online later); `ImageStorage` (Cloudinary now) |
| State machine | Order status transitions per role |
| Adapter | Supabase Auth and Cloudinary wrapped behind interfaces |
| Singleton | MongoDB connection (cached on `globalThis`) |
| Factory / wrapper | `apiHandler()` HOF producing standard controllers |
| DTO + mapper | Models never leak to the API or UI; responses are mapped DTOs |
| Observer-lite | Polling hook now; SSE later without changing services |

## 4. Authentication & Authorization

**Authentication:** Supabase Auth (email/password). Session in HTTP-only cookies via `@supabase/ssr`. Supabase holds credentials only; no app data.

**Identity mapping:** MongoDB `User.authId` = Supabase user id; `role` (`CUSTOMER` | `OWNER`) lives in MongoDB only (never trusted from client metadata).

**Request flow (protected API):**
1. `middleware.ts` refreshes the session and redirects unauthenticated page requests to `/login?next=…`.
2. Route handler wrapped in `apiHandler({ auth: 'OWNER' })` verifies the user server-side (`supabase.auth.getUser()`), loads the `User` from MongoDB, and checks the role, giving 401/403.
3. Service receives an `actor` (`{ userId, role }`) and enforces **ownership** (e.g., owner's `restaurantId` must match) → defence in depth.

**Signup:** `AuthService.registerCustomer` → create Supabase user (service-role client, server-only) → create `User` doc; compensating delete if the second step fails. Role is hard-coded to `CUSTOMER`. Owners are created only by the seed script.

## 5. Data Architecture (MongoDB)

Money is stored as **integer paise**; ids are ObjectIds; timestamps via Mongoose `timestamps`.

```mermaid
erDiagram
  USER ||--o{ ADDRESS : embeds
  USER ||--o| RESTAURANT : owns
  RESTAURANT ||--o{ MENU_CATEGORY : has
  MENU_CATEGORY ||--o{ MENU_ITEM : contains
  USER ||--o| CART : has
  CART }o--|| RESTAURANT : for
  USER ||--o{ ORDER : places
  RESTAURANT ||--o{ ORDER : receives
```

| Collection | Key fields | Indexes |
|---|---|---|
| `users` | authId, email, name, phone, role, addresses[{label,line1,line2,city,pincode,phone,isDefault}] | `authId` unique, `email` unique |
| `restaurants` | ownerId, name, slug, description, cuisines[], imageUrl, address, isOpen, isActive, minOrderPaise, deliveryFeePaise, avgDeliveryMins | `slug` unique, `ownerId` unique, text(`name`, `cuisines`), `cuisines` |
| `menucategories` | restaurantId, name, sortOrder | (`restaurantId`, `sortOrder`) |
| `menuitems` | restaurantId, categoryId, name, description, pricePaise, isVeg, imageUrl, isAvailable | (`restaurantId`, `categoryId`), text(`name`) |
| `carts` | userId, restaurantId, items[{menuItemId, qty}] | `userId` unique |
| `orders` | customerId, restaurantId, items[{menuItemId,name,pricePaise,qty,isVeg}] (snapshot), address (snapshot), note, paymentMethod, totals{subtotal,deliveryFee,tax,total}, status, statusHistory[{status,at,by,reason}], idempotencyKey | (`customerId`, `createdAt`-desc), (`restaurantId`, `status`, `createdAt`-desc), `idempotencyKey` unique sparse |

**Search:** MongoDB text indexes on restaurants and items; dish-name search resolves matching items to restaurant ids. Upgrade path: Atlas Search.

**Transactions:** order placement (create order + clear cart) uses a Mongo transaction (Atlas runs a replica set). Fallback if unavailable: create order first, then clear the cart (idempotent).

## 6. API Design

REST over JSON under `/api`, Next.js route handlers. Validation with Zod; pagination `?page=&limit=` returning `{ data, page, limit, total }`.

**Standard envelopes**
```json
{ "data": { } }
{ "error": { "code": "VALIDATION_ERROR", "message": "…", "details": [ ] } }
```
Status codes: 200/201, 400 validation, 401, 403, 404, 409 conflict/invalid transition, 429 rate limit, 500.

| Method & path | Auth | Purpose |
|---|---|---|
| GET `/api/health` | – | Health check |
| POST `/api/auth/signup` | – | Register customer |
| GET `/api/me` | any | Current user |
| PUT `/api/me` | any | Update profile |
| GET/POST `/api/addresses`, PUT/DELETE `/api/addresses/[id]` | customer | Address book |
| GET `/api/restaurants` | – | List/search/filter/sort/paginate |
| GET `/api/restaurants/[id]` | – | Restaurant with menu |
| GET/PUT/DELETE `/api/cart`, POST `/api/cart/items`, PATCH/DELETE `/api/cart/items/[itemId]` | customer | Cart |
| GET `/api/cart/summary` | customer | Server-side price summary |
| POST `/api/orders` | customer | Place order (COD) |
| GET `/api/orders`, GET `/api/orders/[id]` | customer | History / detail / tracking |
| POST `/api/orders/[id]/cancel` | customer | Cancel while `PLACED` |
| GET/PUT `/api/owner/restaurant` | owner | Own restaurant profile; open/closed toggle |
| CRUD `/api/owner/categories`, `/api/owner/items` | owner | Menu management |
| GET `/api/owner/orders`, POST `/api/owner/orders/[id]/status` | owner | Incoming orders, transitions |
| POST `/api/uploads/sign` | owner | Signed Cloudinary upload params |

**Controller template**
```ts
export const POST = apiHandler({ auth: 'CUSTOMER', body: placeOrderSchema },
  async ({ actor, body }) => created(await container.orderService.place(actor, body)));
```
`apiHandler` provides request ID, auth guard, Zod parsing, error→HTTP mapping, logging and rate limiting.

## 7. Key Domain Logic (services)

### 7.1 Pricing (`PricingService`)
`subtotal = Σ(price × qty)` from DB; `deliveryFee` from restaurant; `tax = round(subtotal × 5%)` (config); `total = sum`. Never accepts client prices. Flags unavailable items and min-order shortfall.

### 7.2 Cart (`CartService`)
One cart per user, one restaurant per cart. Adding an item from another restaurant returns 409 `CART_RESTAURANT_CONFLICT` unless `replace=true`. Quantity limits (1–20 per item).

### 7.3 Order placement (`OrderService.place`)
1. Load cart; verify restaurant `isOpen` and `isActive`.
2. Re-fetch items; verify availability; compute totals (PricingService); check min order.
3. Snapshot items and address; set `PLACED`, append history.
4. Persist inside a transaction and clear the cart; idempotency key prevents duplicate submits.

### 7.4 Order state machine
```mermaid
stateDiagram-v2
  [*] --> PLACED
  PLACED --> ACCEPTED: owner
  PLACED --> REJECTED: owner
  PLACED --> CANCELLED: customer
  ACCEPTED --> PREPARING: owner
  PREPARING --> OUT_FOR_DELIVERY: owner
  OUT_FOR_DELIVERY --> DELIVERED: owner
  REJECTED --> [*]
  CANCELLED --> [*]
  DELIVERED --> [*]
```
A single `ORDER_TRANSITIONS` table (from, to, allowed role) drives validation; invalid transitions throw `ConflictError` (409).

## 8. Frontend Architecture

- **Rendering:** Server Components for public, SEO-relevant pages (home, restaurant list/detail); Client Components for interactive areas (cart, checkout, owner dashboard).
- **Data fetching:** TanStack Query on the client via typed API client functions in `src/lib/api-client.ts`; query keys per resource; optimistic updates for cart; polling (`refetchInterval` 10 s, stops on terminal status, pauses when tab hidden) for order tracking.
- **Forms:** react-hook-form + Zod resolver using the same schemas as the server (`src/validators`).
- **UI:** shadcn/ui primitives, Tailwind design tokens, mobile-first, skeleton/empty/error states as shared components; toasts for feedback.
- **State:** server state in TanStack Query; minimal client state (cart drawer open, filters in URL params). No global store needed.
- **Routing/guards:** route groups per role; middleware plus server-side layout checks.
- **Images:** `next/image` with Cloudinary remote pattern; transformations by URL.

## 9. Image Upload Flow

1. Owner picks a file → client validates type/size.
2. Client calls `POST /api/uploads/sign` → server (owner-only) returns a short-lived signature, folder and timestamp.
3. Client uploads directly to Cloudinary; receives `secure_url`.
4. Client submits the URL with the profile/item form; the server validates the URL host belongs to our Cloudinary cloud.

The API secret never leaves the server. `ImageStorage` interface allows switching provider.

## 10. Cross-Cutting Concerns

| Concern | Approach |
|---|---|
| **Configuration** | `src/lib/env.ts` validates env with Zod at boot; server-only vars never imported by client code; `.env.example` committed |
| **Error handling** | Typed `AppError` hierarchy; one mapper to HTTP; UI error boundaries and toasts |
| **Logging** | JSON logger (pino-style) with request ID, user ID, route, latency; no PII or secrets in logs |
| **Validation** | Zod at every API boundary and in forms; Mongoose schema constraints as backup |
| **Security** | HTTPS; HTTP-only cookies; JWT verified server-side; RBAC + ownership; rate limiting (auth/order/upload; in-memory for MVP, upgrade to Upstash Redis for multi-instance); security headers (CSP, HSTS, X-Content-Type-Options, frame-ancestors); output escaped by React; NoSQL-injection prevention through Zod-typed inputs and no raw operators from users; CSRF mitigated through SameSite cookies and JSON-only mutation endpoints |
| **Performance** | Pagination everywhere; indexes above; lean queries (`.lean()`) and projections; server components and caching for public lists (short revalidate); image CDN |
| **Observability** | Health endpoint, structured logs, optional Sentry |
| **Testing** | Unit: services (fake repositories) incl. pricing and state machine; integration: API handlers with `mongodb-memory-server`; component tests with RTL; E2E with Playwright (critical flows) |
| **i18n / Money** | INR only; `money.ts` formats paise → ₹ via `Intl.NumberFormat('en-IN')` |

## 11. Deployment & Environments

| Env | Hosting | Data |
|---|---|---|
| Local | `next dev` | Atlas dev database (+ seed) |
| Preview | Vercel preview per PR | Atlas dev database |
| Production | Vercel | Atlas production database (separate DB/cluster), separate Supabase project recommended |

**CI (GitHub Actions):** install → lint → typecheck → unit/integration tests → build; E2E on main. **CD:** Vercel Git integration. **Secrets:** Vercel env vars; service-role and Cloudinary secret are server-only. Atlas network access allows Vercel (tightened at release).

**Seeding:** `npm run seed` (idempotent upserts by slug/email); production seed run once at release.

## 12. Scalability & Evolution Path

| Need | MVP | Later |
|---|---|---|
| Real-time order updates | Polling | SSE/WebSocket or managed realtime |
| Payments | COD strategy | Razorpay/Stripe strategy + webhooks |
| Notifications | None | Email/SMS/push via `Notifier` interface |
| Search | Mongo text index | Atlas Search / dedicated engine |
| Rate limiting | In-memory | Redis |
| Roles | Customer, Owner | Admin, delivery partner |
| Restaurants | Seeded | Onboarding and approval flow |
| Mobile app | – | Reuse the same `/api` (JWT bearer support) |

## 13. Risks & Mitigations

- **Dual-write signup (Supabase + Mongo):** compensating cleanup and a reconcile step on first login (create missing `User`).
- **Free tier limits (Atlas M0, Cloudinary credits, Vercel):** pagination, image transformations, monitor usage.
- **Polling load:** 10 s interval, stop on terminal status, pause in background tabs.
- **In-memory rate limiter on serverless is per-instance:** acceptable for MVP; documented upgrade to Redis.

## 14. Story Traceability

| Architecture area | Stories |
|---|---|
| Layers, folder structure, infra (§3, §10) | 1, 2, 3 |
| Auth and authorization (§4) | 4–7 |
| Data and seed (§5) | 8 |
| Image upload (§9) | 9, 10, 12 |
| Owner APIs/services | 10–13, 25, 26 |
| Discovery and search | 14–16 |
| Cart, pricing, orders (§7) | 17–24 |
| Hardening (§10) | 27–32 |
