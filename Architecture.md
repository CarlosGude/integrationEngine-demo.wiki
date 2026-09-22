# Architecture

The demo uses **Domain-Driven Design** with clear separation of concerns: integrations, domain logic, and infrastructure.

## Layers

```
┌─────────────────────────────────────────┐
│ HTTP Layer (Controller, Middleware)     │  Entry point
├─────────────────────────────────────────┤
│ Application Layer (Use Cases)           │  Orchestration
│  - MovieCatalogGateway.sendMany()       │  - Coordinate integrations
│  - BillingService.processPayment()      │
├─────────────────────────────────────────┤
│ Domain Layer (Aggregates, Values)       │  Business logic
│  - Movie aggregate                      │  - Calculate rental price
│  - Transaction value object             │  - Validate payment
├─────────────────────────────────────────┤
│ Infrastructure Layer                    │  Technical detail
│  - IntegrationEngine clients            │  - API adapters
│  - Middleware pipeline (retry, limits)  │  - Rate limiting
│  - Webhook parser (Stripe HMAC)         │  - Webhook verification
└─────────────────────────────────────────┘
```

## Domain Contexts

### 1. **Catalog** (Movie Management)

**Actors:**
- Movie aggregate (id, title, rating, genre)
- Rental entity (movie_id, renter_id, status)

**Use cases:**
- `MovieCatalogGateway::send()` — Fetch single movie
- `MovieCatalogGateway::sendMany()` — Fetch 20 movies in parallel (5-13x speedup)
- Graceful failure: missing movies return `null`

**Integration:** TMDB REST API

### 2. **Billing** (Payment Processing)

**Actors:**
- Transaction aggregate (id, amount, status, currency)
- Payment intent (Stripe reference)

**Use cases:**
- `CreatePaymentIntentAction` — Send payment to Stripe
- `handleStripeWebhook()` — Listen for `payment_intent.succeeded`
- Webhook verification via HMAC signature

**Integration:** Stripe API (outbound + webhooks)

### 3. **Pricing** (Price Calculations)

**Actors:**
- Rental price (base + tax)
- Supplier pricing (CSV feed)

**Use cases:**
- `GetPricesAction` — Fetch supplier pricing
- Calculate total rental cost
- Currency conversion if needed

**Integration:** Supplier CSV

### 4. **Tour** (Interactive Guide)

**Actors:**
- Tour step (title, description, code snippet)
- Real-time metrics (request count, response time)

**Use cases:**
- Render bilingual guide (/en/tour, /es/tour)
- Publish metrics via Mercure to browsers
- Measure integration performance

**Integration:** In-memory (no external API)

### 5. **Shared** (Infrastructure)

**Middleware Pipeline:**
- `RateLimitMiddleware` — Prevent API throttling
- `RetryMiddleware` — Exponential backoff on failure
- Request/response logging

**Utilities:**
- YAML to PHP config loading
- Symfony Webhook parser
- Mercure real-time updates

## How Data Flows

### Happy Path: Browsing Movies

```
GET /en/store
  ↓
StorefrontController
  ↓
MovieCatalogGateway.sendMany(movie_ids: [1..20])
  ↓
IntegrationEngine.sendMany()
  ├─→ [Parallel HTTP requests to TMDB]
  ├─→ Response mapper transforms to Movie aggregate
  ├─→ Middleware (rate limit, retry on 429)
  └─→ Result: 20 Movie objects (or null on error)
  ↓
Render template with movies
  ↓
Publish metrics via Mercure
  ↓
Browser displays /en/store with live metrics
```

### Payment Flow

```
POST /webhook/stripe
  ↓
MercureUpdateController.handleStripeWebhook()
  ↓
SymfonyWebhookComponent.verifySignature()
  ├─→ Check HMAC signature
  ├─→ Verify timestamp (prevent replay attacks)
  └─→ Payload is authentic ✓
  ↓
WebhookEventDispatcher
  ├─→ Map Stripe event to domain event
  └─→ Dispatch to BillingListener
  ↓
BillingListener handles payment_intent.succeeded
  ├─→ Update transaction status
  ├─→ Publish "payment confirmed" via Mercure
  └─→ Return 200 OK to Stripe
```

### Real-Time Updates (Mercure)

```
Backend
  ├─→ sendMany() completes
  ├─→ Publish("admin/metrics", {count: 20, time: 234ms})
  └─→ via symfony/mercure HubInterface

Browser (subscribed to "admin/metrics")
  ├─→ WebSocket receives update
  ├─→ JavaScript event listener fires
  └─→ DOM updates (request count, response time)
```

## Configuration

**Per-integration:**

```yaml
# config/packages/integration_engine.yaml
integrations:
  tmdb:
    base_url: https://api.themoviedb.org
    client: rest                    # Client type
    headers:
      Authorization: Bearer ${TMDB_ACCESS_TOKEN}
    config_path: '%kernel.project_dir%/src/Integrations/Tmdb/Config.yaml'
```

**No database.** Removed in T-11 because the demo doesn't persist data.

## Testing Strategy

**Unit Tests (35):**
- Domain logic (Movie aggregate, Rental calculations)
- Mappers (JSON → Movie, CSV → Price)
- Middleware (retry behavior, rate limit)

**Functional Tests (30):**
- Controller routes (storefront, tour, webhook)
- Integration action integration (TMDB REST, Stripe form-encoded)
- End-to-end Mercure publishing

**Quality Gates:**
- PHPStan level max (0 violations after baseline 7)
- Deptrac (0 architecture violations, UI layer captured)
- Code style (PHP-CS-Fixer)
- Production install (--no-dev)

Run all: `make qa`

## Key Design Decisions

### 1. No Persistence
The app reads from APIs, not a database. Doctrine was removed (T-11). This keeps the demo focused on **integration patterns**, not CRUD.

### 2. IntegrationEngine v7.0 Model
Each integration declares its client type (`rest`, `graphql`, `custom`). The engine handles middleware, retry, and parallelism. Per-integration config replaces v6.0's global client model.

### 3. Middleware Pipeline
Custom middleware (retry, rate limit) are **inline** to a specific client. Not global. This lets each integration have its own resilience strategy.

### 4. Webhook Verification
Stripe webhook handler verifies HMAC + timestamp. Stored nothing; the webhook triggers the purchase flow.

### 5. Parallelism via sendMany()
`MovieCatalogGateway.sendMany()` bundles 20 requests into parallel HTTP calls. Measured: 5-13x faster than serial. The engine handles the concurrency; we just pass an array.

---

**[← Back to Home](Home)** | **[Continue to API Integrations →](API-Integrations)**
