# Architecture

The demo separates each bounded context into Domain / Application / Infrastructure layers, with all IntegrationEngine integrations kept in one flat location, `src/Integrations/`.

> **Before reading further:** not everything described below is reachable from the running app. Each section below is marked **live** (reachable from a route, the tour's snippets, or a CLI command that actually runs) or **implemented, unreachable** (real code, unit-tested, but nothing calls it). See [FAQ](FAQ) for the full explanation.

## Layers

```
┌─────────────────────────────────────────┐
│ HTTP Layer (Controller)                 │  Entry point
├─────────────────────────────────────────┤
│ Application Layer (Gateways)            │  Orchestration
│  - MovieCatalogGateway::sendMany()      │  - live (storefront)
│  - RentalPaymentGateway::rentMovie()    │  - live, CLI-only (SimulateRentalCommand)
├─────────────────────────────────────────┤
│ Domain Layer                            │  Business logic
│  - Movie (aggregate)                    │
│  - RentalPayment (readonly DTO — not persisted, no status transitions) │
├─────────────────────────────────────────┤
│ Infrastructure Layer                    │  Technical detail
│  - IntegrationEngine Actions/Mappers    │  - one per protocol
│  - Middleware (rate limit; retry/circuit-breaker exist but aren't wired) │
│  - Stripe webhook parser (HMAC)         │  - live, verifies + logs
└─────────────────────────────────────────┘
```

## Domain Contexts

### 1. **Catalog** (Movie Management) — live

**Real classes:**
- `App\Catalog\Domain\Movie` — readonly aggregate, no persistence
- `App\Catalog\Application\MovieCatalogGateway` — the Anti-Corruption Layer between TMDB's shape and the domain

**What it does:**
- `getMovieById()` — fetch a single movie
- `getMoviesByIdBatch()` — fetch N movies via `sendMany()` (parallel, 5-13x speedup)
- Missing movies come back as `null` in the batch result, not an exception

**Integration:** TMDB REST API. Reachable via `StorefrontController` → `GET /{_locale}/store`.

### 2. **Billing** (Payment Processing) — live, but CLI-only

**Real classes:**
- `App\Billing\Domain\RentalPayment` — a `final readonly` DTO (`paymentIntentId`, `movieId`, `amountCents`, `currency`, `status`, `clientSecret`). Not an entity, not persisted, no status transitions to track.
- `App\Billing\Application\RentalPaymentGateway::rentMovie()` — creates a real Stripe PaymentIntent
- `App\Billing\Infrastructure\EventListener\StripePaymentIntentEventListener` — receives the mapped webhook event and **logs it**. That's the entire handler; nothing else happens.

**How to actually trigger this:** `bin/console billing:simulate-rental [movie-id] [--chaos]` — there is no web route or template for renting a movie. Tour steps 5 ("Renting a Movie") and 6 ("Payment Confirmation") show the real code but nothing in the browser calls it.

**Integration:** Stripe API (outbound form-urlencoded PaymentIntent creation + inbound webhook via Symfony's Webhook component).

### 3. **Pricing** (CSV + GraphQL) — implemented, unreachable

**Real classes:**
- `App\Pricing\Infrastructure\Http\CsvClientAdapter` — parses CSV responses
- `App\Integrations\Supplier\SupplierIntegration::getPrices()` — calls `IntegrationRegistry::get('supplier')`
- `App\Integrations\Countries\GetCountries\GetCountriesAction` — GraphQL query

**Caveat, verified by reading the code:** `SupplierIntegration` isn't registered under `config/packages/integration_engine.yaml`'s `integrations:` at all — calling it would fail. `countries` *is* registered, but nothing in `src/` calls `GetCountriesAction` outside its own class. There is no `PriceCatalog` or `StoreRegion` service, and no controller displays supplier pricing or country-based pricing. Both integrations exist only as tested, standalone code.

### 4. **Tour** (Code walkthrough) — snippets live, execution is a stub

**Real classes:**
- `App\Tour\Infrastructure\YamlTourRegistry` — loads `config/tour.yaml`
- `App\Tour\Infrastructure\SourceSnippetExtractor` — pulls the exact lines between `// tour:start` / `// tour:end` markers out of the real source files, so the snippet shown can't drift from the code

**What's NOT real:** `TourController::run()` is a stub. Every step's "Run" button posts to `/{_locale}/tour/{stepId}/run` and gets back a hardcoded `{"success": true, "message": "Step executed"}` with an empty trace — the source comment literally says `// This is a placeholder - actual step execution would happen here`. No metrics are published anywhere when you click it.

### 5. **Shared** (Infrastructure)

**Middleware (`src/Shared/Infrastructure/Middleware/`):**
- `RateLimitMiddleware` — **live**, wired into `tmdb`'s `middlewares:` in `config/packages/integration_engine.yaml`
- `RetryMiddleware` — real exponential-backoff implementation, but not wired into any integration's `middlewares:` — only reachable via `billing:simulate-rental --chaos`

**Resilience (`src/Shared/Infrastructure/Resilience/`):**
- `CircuitBreaker`, `FallbackStrategy` — same situation as `RetryMiddleware`: real, tested, not wired into the live pipeline

## How Data Flows

### Live: Browsing Movies

```
GET /{_locale}/store
  ↓
StorefrontController::index()
  ↓
MovieCatalogGateway::getMoviesByIdBatch(20 curated TMDB ids)
  ↓
IntegrationRegistry::get('tmdb')->sendMany($requests)
  ├─→ Parallel HTTP requests to TMDB (through RateLimitMiddleware)
  ├─→ GetMovieMapper transforms each response into a Movie
  └─→ Missing/failed movies become null, not an exception
  ↓
Render storefront.html.twig with the movies
```

### Live (CLI-only): Payment

```
bin/console billing:simulate-rental 550
  ↓
RentalPaymentGateway::rentMovie()
  ↓
IntegrationRegistry::get('stripe')->send('create_payment_intent', ...)
  ↓ (real Stripe API call, form-urlencoded body)
RentalPayment DTO returned (paymentIntentId, status, clientSecret, ...)
```

Separately, when Stripe (or a test event) hits the real webhook endpoint:

```
POST /webhook/stripe
  ↓
Symfony's built-in webhook controller (_webhook_controller)
  ↓
IntegrationEngine's webhook request parser verifies the Stripe-Signature HMAC
  ↓
StripePaymentIntentConsumer maps the payload to a typed StripePaymentIntentEvent
  ↓
StripePaymentIntentEventListener#[AsEventListener] — logs the event. That's it.
```

There is no code path connecting this to a browser update, a stored transaction, or anything the tour's Run button surfaces.

### Not real: the Mercure "admin" endpoints

`src/Controller/MercureUpdateController.php` and `public/mercure-demo.html` publish to Mercure topics (`admin/payments`, `admin/transactions`, `admin/updates`) — the HTML page's own `<title>` still reads "TransactionEngine", a leftover from an earlier, unrelated prototype. Nothing in the Catalog, Billing, or Tour flows above calls into this controller. If you see code or diagrams elsewhere describing "the webhook publishes a live update via Mercure" — that's describing this orphaned demo, not the actual Stripe webhook flow.

## Configuration

**Per-integration**, in `config/packages/integration_engine.yaml`:

```yaml
integration_engine:
  integrations:
    tmdb:
      base_url: 'https://api.themoviedb.org'
      headers:
        Authorization: 'Bearer %env(TMDB_ACCESS_TOKEN)%'
      config_path: '%kernel.project_dir%/src/Integrations/Tmdb/Tmdb.yaml'
      middlewares:
        - app.middleware.rate_limit
    countries:
      base_url: 'https://countries.trevorblades.com'
      client: graphql
      config_path: '%kernel.project_dir%/src/Integrations/Countries/Countries.yaml'
    stripe:
      client_service: app.client.stripe
      config_path: '%kernel.project_dir%/src/Integrations/Stripe/Stripe.yaml'
```

Note there is no `supplier:` entry at all — confirming it's genuinely unregistered, not just unused.

**No database.** There's no `DATABASE_URL` anywhere in this project — not removed-and-forgotten, a deliberate scope decision (this is a tour, not a real rental business).

## Testing Strategy

**169 tests, 638 assertions** across `tests/`, mirroring `src/` — `Catalog/`, `Pricing/`, `Billing/`, `Shared/`, `Tour/`, `Legacy/`, `Controller/`, `Command/`, `Console/`, plus documentation guard tests (`tests/Documentation/`) that catch stale file paths in the docs.

**Quality Gates:**
- PHPStan level max (0 violations, small baseline)
- Deptrac (0 architecture violations)
- PHP-CS-Fixer code style
- Infection mutation testing: MSI ≥ 58%, covered-code MSI ≥ 63% (raised incrementally, see `infection.json5`)
- Production install check (`--no-dev`)

Run all: `make ci`

## Key Design Decisions

### 1. No Persistence
Deliberate, not a gap — see `docs/TAREAS.md`'s "Decisiones de alcance" in the repo. This keeps the demo focused on **integration patterns**, not CRUD, and avoids a dashboard that would show hollow-looking test data.

### 2. IntegrationEngine v7.0 Model
Each integration declares its client type (`rest` is the default, `graphql`, or a custom `client_service`). The engine handles middleware, retry, and parallelism per integration — replacing v6.0's global client model.

### 3. Middleware Pipeline
Middleware is configured per integration via the `middlewares:` key. Only `RateLimitMiddleware` is actually wired (to `tmdb`); `RetryMiddleware` and the resilience classes exist but aren't attached to any integration's pipeline yet.

### 4. Webhook Verification, Not Yet Action
The Stripe webhook handler verifies HMAC + timestamp for real, maps the payload to a typed event for real — and then just logs it. No transaction is stored, no rental status changes, nothing is pushed to a browser.

### 5. Parallelism via sendMany()
`MovieCatalogGateway::getMoviesByIdBatch()` bundles 20 requests into parallel HTTP calls. Measured: 5-13x faster than serial. This one is genuinely live — try it at `/en/store`.

---

**[← Back to Home](Home)** | **[Continue to API Integrations →](API-Integrations)**
