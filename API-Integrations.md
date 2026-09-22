# API Integrations

The demo implements **4 protocols** with the same Action → Mapper → Response shape. Only TMDB and Stripe are actually reachable from the running app — see the reachability note on each section.

## 1. TMDB — REST API (JSON) — **live**

**Purpose:** Fetch movie details
**Protocol:** REST over HTTPS
**Authentication:** Bearer token
**Reachable via:** `GET /{_locale}/store` (storefront)

### The Action

```php
// src/Integrations/Tmdb/GetMovie/GetMovieAction.php
final class GetMovieAction extends AbstractAction
{
    public static function getName(): string { return 'get_movie'; }
    public static function hasResponse(): bool { return true; }
    public static function mapper(): string { return GetMovieMapper::class; }
}
```

Actions carry no HTTP logic — method, path, and auth live in `src/Integrations/Tmdb/Tmdb.yaml`. The engine builds the request from that YAML plus the action's context.

### Parallel Fetching (real, live in the storefront)

```php
// src/Catalog/Application/MovieCatalogGateway.php
public function getMoviesByIdBatch(array $movieIds): array
{
    $engine = $this->integrationRegistry->get('tmdb');

    $requests = [];
    foreach ($movieIds as $movieId) {
        $requests[$movieId] = new EngineRequest(
            actionName: 'get_movie',
            context: DefaultActionContext::create(['movie_id' => $movieId]),
        );
    }

    $results = $engine->sendMany($requests); // parallel, ~5-13x faster than serial
    // ... map each GetMovieResponse into a Movie, missing ones become null
}
```

### Configuration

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
```

**Try it:** `GET /en/store` → 20 movies loaded in parallel.

---

## 2. Stripe — form-urlencoded outbound + inbound webhook — **live, but CLI-only**

**Purpose:** Process payments
**Outbound protocol:** POST with form-urlencoded body (Stripe's API doesn't accept JSON)
**Inbound protocol:** webhook, HMAC-signed
**Reachable via:** `bin/console billing:simulate-rental` — there is **no web route** for this.

### Creating a Payment Intent

```php
// src/Billing/Application/RentalPaymentGateway.php
public function rentMovie(int $movieId, int $amountCents = 500, string $currency = 'usd'): RentalPayment
{
    $response = $this->stripe->createPaymentIntent($amountCents, $currency, ['movie_id' => $movieId]);

    return RentalPayment::fromInfrastructure(
        paymentIntentId: $response->id(),
        movieId: $movieId,
        amountCents: $amountCents,
        currency: $currency,
        status: $response->status(),
        clientSecret: $response->clientSecret(),
    );
}
```

`RentalPayment` is a `final readonly` DTO — nothing is persisted, there's no status to transition later.

### The Real Webhook Handler

```php
// src/Integrations/Stripe/Webhook/StripePaymentIntentConsumer.php
#[AsRemoteEventConsumer('stripe')]
final readonly class StripePaymentIntentConsumer implements ConsumerInterface
{
    use ConsumesWebhookEvents;

    protected function mapper(): AbstractWebhookMapper
    {
        return new StripePaymentIntentMapper();
    }
}
```

`POST /webhook/stripe` is handled by **Symfony's own webhook controller**, which verifies the `Stripe-Signature` HMAC, hands the payload to this consumer, which maps it to a typed `StripePaymentIntentEvent` and dispatches it. The only listener:

```php
// src/Billing/Infrastructure/EventListener/StripePaymentIntentEventListener.php
#[AsEventListener(event: StripePaymentIntentEvent::class)]
public function onStripePaymentIntentSucceeded(StripePaymentIntentEvent $event): void
{
    $this->logger->info('Stripe payment intent succeeded', [/* ... */]);
}
```

That's the entire handler. Signature verification and payload mapping are real; nothing downstream of the log line happens — no stored transaction, no browser update.

> **Not this:** `src/Controller/MercureUpdateController.php` also has a `handleStripeWebhook()` method that publishes to Mercure. It is **not** wired to `/webhook/stripe` — it's a separate, unreachable endpoint (`/api/mercure/webhook`) left over from an unrelated earlier prototype. Don't confuse the two.

### Configuration

```yaml
integration_engine:
  integrations:
    stripe:
      client_service: app.client.stripe   # custom client — Stripe needs form-urlencoded, not JSON
      config_path: '%kernel.project_dir%/src/Integrations/Stripe/Stripe.yaml'
```

**Try it:** `bin/console billing:simulate-rental 550` (rents "Fight Club"). Add `--chaos` to inject random timeouts/rate-limit failures and see the resilience code run for real.

---

## 3. Countries — GraphQL API — **implemented, unreachable**

**Purpose:** Fetch geographic data
**Protocol:** GraphQL
**Authentication:** None (public API)

### The Action

```php
// src/Integrations/Countries/GetCountries/GetCountriesAction.php
final class GetCountriesAction extends AbstractAction
{
    public static function getName(): string { return 'get_countries'; }
    public static function mapper(): string { return GetCountriesMapper::class; }

    public static function getGraphQLQuery(): string
    {
        return <<<'GRAPHQL'
        { countries { code name continent { name } } }
        GRAPHQL;
    }
}
```

### Configuration

```yaml
integration_engine:
  integrations:
    countries:
      base_url: 'https://countries.trevorblades.com'
      client: graphql
      config_path: '%kernel.project_dir%/src/Integrations/Countries/Countries.yaml'
```

**Reachability, verified by reading the code:** this integration *is* registered, and it's unit-tested (`GetCountriesMapperTest`), but nothing else in `src/` calls `get_countries` — no controller, no console command, no tour snippet. It demonstrates the GraphQL client shape; it isn't part of any user-facing flow today.

---

## 4. Supplier — CSV File (Text) — **implemented, unreachable, not even registered**

**Purpose:** Fetch pricing data
**Protocol:** HTTP GET returning CSV text

### The Facade

```php
// src/Integrations/Supplier/SupplierIntegration.php
final readonly class SupplierIntegration
{
    public function getPrices(): GetPricesResponse
    {
        $engine = $this->registry->get('supplier'); // would throw: 'supplier' isn't registered
        return $engine->send('get_prices');
    }
}
```

### CSV Parsing

```php
// src/Pricing/Infrastructure/Http/CsvClientAdapter.php
final class CsvClientAdapter implements CsvClientAdapterInterface
{
    public function parseCSV(string $csvContent): array
    {
        // splits lines, first row is the header, str_getcsv per row
    }
}
```

**Reachability, verified by reading the code:** `config/packages/integration_engine.yaml` has **no `supplier:` entry at all**. Calling `SupplierIntegration::getPrices()` today would fail at `IntegrationRegistry::get('supplier')`. It's covered by a mapper unit test (`GetPricesMapperTest`), which tests the mapper directly and never goes through the registry — that's why this gap doesn't surface as a failing test.

---

## Middleware (the one that's actually live)

```php
// src/Shared/Infrastructure/Middleware/RateLimitMiddleware.php — wired to tmdb
final class RateLimitMiddleware extends AbstractClientMiddleware
{
    private const MAX_REQUESTS_PER_SECOND = 40;

    public function process(AbstractAction $action, ?ActionContextInterface $context, ?RequestHeadersInterface $headers, callable $next): array
    {
        $this->checkRateLimit(); // throws RuntimeException past 40 req/s
        return $next($action, $context, $headers);
    }
}
```

`RetryMiddleware` (exponential backoff, 100ms/200ms/400ms, transient-vs-permanent error classification) is real and tested, but isn't attached to any integration's `middlewares:` list — it only runs when invoked directly, via `billing:simulate-rental --chaos`.

---

## Comparison

| Feature | TMDB (REST) | Stripe (form + webhook) | Countries (GraphQL) | Supplier (CSV) |
|---------|------------|---------------|-------------------|----------------|
| Protocol | REST/JSON | REST/form-encoded + webhook | GraphQL/JSON | HTTP/CSV text |
| Auth | Bearer token | Secret key | None | None |
| Registered in `integration_engine.yaml` | ✅ | ✅ | ✅ | ❌ |
| Called from anywhere in `src/` | ✅ (storefront) | ✅ (CLI command) | ❌ | ❌ |
| Unit tests | ✅ | ✅ | ✅ | ✅ |
| Parallelism | ✅ `sendMany()` | ❌ (single request) | Untested in practice (unreachable) | Untested in practice (unreachable) |

---

**[← Back to Architecture](Architecture)** | **[Back to Home](Home)**
