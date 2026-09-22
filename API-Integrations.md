# API Integrations

The demo uses **4 different protocols** to show how IntegrationEngine handles diverse API styles.

## 1. TMDB — REST API (JSON)

**Purpose:** Fetch movie details  
**Protocol:** REST over HTTPS  
**Authentication:** Bearer token  
**Response:** JSON

### How It Works

```php
// src/Integrations/Tmdb/GetMovie/GetMovieAction.php
class GetMovieAction extends AbstractIntegrationAction
{
    public function execute(Request $request): Response
    {
        // 1. Engine sends request to https://api.themoviedb.org/3/movie/{id}
        // 2. Response is a JSON object: {id, title, overview, vote_average, ...}
        // 3. GetMovieMapper transforms to Movie domain aggregate
        // 4. Return Response with Movie object
    }
}
```

### Parallel Fetching

```php
// src/Catalog/Application/MovieCatalogGateway.php
public function sendMany(array $movieIds): array
{
    return $this->engine->sendMany(
        movies: $movieIds,
        integration: 'tmdb',
        action: GetMovieAction::class
    );
    // Engine sends 20 HTTP requests in parallel
    // ~230ms total (vs ~2000ms serial)
}
```

### Configuration

```yaml
integrations:
  tmdb:
    base_url: https://api.themoviedb.org/3
    client: rest
    headers:
      Authorization: Bearer ${TMDB_ACCESS_TOKEN}
    config_path: '%kernel.project_dir%/src/Integrations/Tmdb/Config.yaml'
```

**Test:** `GET /en/store` → 20 movies loaded in parallel

---

## 2. Stripe — REST API (form-urlencoded)

**Purpose:** Process payments  
**Protocol:** POST with form-urlencoded body  
**Authentication:** Secret key  
**Response:** JSON

### Payment Flow

```php
// src/Billing/Actions/CreatePaymentIntentAction.php
$response = $engine->send(
    integration: 'stripe',
    action: CreatePaymentIntentAction::class,
    payload: ['amount' => 2999, 'currency' => 'usd']
);
// Body is sent as: amount=2999&currency=usd (form-encoded)
// Not JSON — Stripe's form API style
```

### Webhook Handler

```php
// src/Controller/MercureUpdateController.php
public function handleStripeWebhook(Request $request): Response
{
    $payload = json_decode($request->getContent(), true);
    
    // 1. Engine verifies HMAC signature
    // 2. Checks timestamp (prevent replay)
    // 3. Payload is authentic
    
    if ($payload['type'] === 'payment_intent.succeeded') {
        // Publish to Mercure: "payment confirmed"
        $this->hub->publish(new Update(
            topics: 'admin/payments',
            data: json_encode([...])
        ));
    }
    
    return new JsonResponse(['success' => true]);
}
```

### Configuration

```yaml
integrations:
  stripe:
    base_url: https://api.stripe.com/v1
    client_service: stripe_adapter  # Custom adapter (form-encoded)
    headers:
      Authorization: Bearer ${STRIPE_SECRET_KEY}
```

**Test:** `POST /webhook/stripe` with Stripe test event

---

## 3. Countries — GraphQL API

**Purpose:** Fetch geographic data  
**Protocol:** GraphQL  
**Authentication:** None (public API)  
**Response:** JSON (GraphQL structure)

### GraphQL Query

```php
// src/Integrations/Countries/GetCountries/GetCountriesAction.php
$query = <<<'GQL'
{
  countries {
    code
    name
    continent { name }
  }
}
GQL;

$response = $engine->send(
    integration: 'countries',
    action: GetCountriesAction::class,
    payload: ['query' => $query]
);
```

### Configuration

```yaml
integrations:
  countries:
    base_url: https://countries.trevorblades.com
    client: graphql  # GraphQL adapter
    config_path: '%kernel.project_dir%/src/Integrations/Countries/Countries.yaml'
```

**Status:** Commented out (no active consumer in demo)

---

## 4. Supplier — CSV File (Text)

**Purpose:** Fetch pricing data  
**Protocol:** HTTP GET (returns text)  
**Authentication:** None  
**Response:** CSV (pipe-separated)

### CSV Parsing

```php
// src/Pricing/Infrastructure/Http/CsvClientAdapter.php
private static function columns(string $line): array
{
    return array_map(
        fn (?string $value): string => (string) $value,
        str_getcsv($line, ',', '"', ''),  // No escape char (RFC 4180)
    );
}
```

### Configuration

```yaml
integrations:
  supplier:
    base_url: https://supplier.example.com
    client: rest  # Uses standard REST client
    config_path: '%kernel.project_dir%/src/Integrations/Supplier/Supplier.yaml'
```

**Test:** `GET /en/store` displays pricing from CSV

---

## Middleware Pipeline

All integrations pass through:

### 1. **Rate Limiting**

```php
// Prevent API throttling
class RateLimitMiddleware extends AbstractClientMiddleware
{
    public function process(Request $request, callable $next): Response
    {
        sleep(0.1); // 100ms delay between requests
        return $next($request);
    }
}
```

### 2. **Retry on Failure**

```php
// Exponential backoff: 1s, 2s, 4s, 8s
class RetryMiddleware extends AbstractClientMiddleware
{
    public function process(Request $request, callable $next): Response
    {
        for ($attempt = 0; $attempt < 4; $attempt++) {
            try {
                return $next($request);
            } catch (HttpException $e) {
                if ($attempt === 3) throw $e;
                sleep(2 ** $attempt);
            }
        }
    }
}
```

---

## Comparison

| Feature | TMDB (REST) | Stripe (form) | Countries (GraphQL) | Supplier (CSV) |
|---------|------------|---------------|-------------------|----------------|
| Protocol | REST/JSON | REST/form-encoded | GraphQL/JSON | HTTP/Text |
| Auth | Bearer token | Secret key | None | None |
| Endpoint | `/3/movie/{id}` | `/v1/payment_intents` | GraphQL query | CSV URL |
| Response | JSON object | JSON object | JSON (GraphQL) | CSV text |
| Parallelism | ✅ Yes (sendMany) | ❌ No (webhooks) | ✅ Yes | ✅ Yes |
| Error handling | Retry middleware | Webhook verification | Retry + fallback | Rate limit |

---

**[← Back to Architecture](Architecture)** | **[Back to Home](Home)**
