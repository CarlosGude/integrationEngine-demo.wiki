# FAQ

## General

**Q: What is IntegrationEngine?**

A: A Symfony bundle that handles external API integrations. It provides:
- Multi-protocol support (REST, GraphQL, CSV, webhooks)
- Middleware pipeline (rate limiting is live in this demo; retry/circuit-breaker exist but aren't wired)
- Parallel request batching (`sendMany()`)
- Type-safe configuration
- Webhook verification (HMAC)

See [IntegrationEngine GitHub](https://github.com/CarlosGude/integrationEngine).

**Q: Does the tour's "Run" button actually execute the code shown?**

A: **No, not yet.** `TourController::run()` (`src/Controller/TourController.php`) is a stub — it returns a fixed `{"success": true}` and an empty trace for every step, no matter which one you click. The source has a literal comment: `// This is a placeholder - actual step execution would happen here`. The code snippets themselves are real (extracted live from source, so they can't drift from the actual implementation) — but clicking Run doesn't run them. This is the most important thing to know before exploring the tour.

**Q: Which integrations actually work if I click around the app?**

A: Only two, out of four implemented:
- **TMDB (REST)** — fully live, powers `/en/store`.
- **Stripe (form-urlencoded + webhook)** — live, but only from the CLI: `bin/console billing:simulate-rental`. There's no web route to rent a movie.
- **Supplier (CSV)** — implemented and unit-tested, but not even registered in `config/packages/integration_engine.yaml`. Calling it would fail.
- **Countries (GraphQL)** — implemented, registered, and unit-tested, but nothing in the codebase calls it.

**Q: Do I need a database to run this demo?**

A: No, and you never will — persistence was deliberately descoped, not just deferred. The demo focuses on **API integration patterns**, not data storage: no rentals, no payment history, and no webhook log are ever saved. The Stripe webhook handler verifies and maps events for real, then just logs them (`StripePaymentIntentEventListener`) — nothing is written to disk or pushed live to the browser on that path.

**Q: Can I use this as a template for my app?**

A: As an example of IntegrationEngine's Action/Mapper/Response pattern, yes. As a template for a real rental app, no — you'd need to add persistence, wire up the missing integrations, and replace the tour's stubbed "Run" endpoint with real execution.

---

## Setup & Local Development

**Q: `make up` fails. What do I do?**

A:
```bash
docker compose config -q    # Validate YAML
docker compose ps           # Check services
docker compose logs php     # See PHP errors
docker compose down && docker compose up -d --wait
```

**Q: I don't see movies on /en/store. Why?**

A: You need a TMDB API token:
1. Go to https://www.themoviedb.org/settings/api
2. Create an app (free tier)
3. Copy your "API Read Access Token"
4. Set in `.env.local`: `TMDB_ACCESS_TOKEN=your_token_here`
5. Restart: `docker compose restart php`

Without it, the /en/store page loads but movies stay blank.

**Q: How do I run tests locally?**

A:
```bash
make test          # Run all 169 tests
make test TEST=tests/Catalog/...  # Run specific test
```

**Q: Code quality checks won't pass. Help?**

A:
```bash
make cs-fix        # Auto-fix code style
make stan          # Show static analysis errors
make deptrac       # Show architecture violations
```

---

## API Integration

**Q: How do I add a new integration (e.g., Zapier)?**

A:
1. Create `src/Integrations/Zapier/` with an Action class
2. Declare in `config/packages/integration_engine.yaml`:
   ```yaml
   integrations:
     zapier:
       base_url: https://hooks.zapier.com
       client: rest
       headers:
         Authorization: Bearer ${ZAPIER_TOKEN}
   ```
3. Use it: `$engine->send(integration: 'zapier', action: MyAction::class)`
4. Test with `make test`

**Q: Why is sendMany() 5-13x faster?**

A: It makes HTTP requests in parallel, not serial. The engine uses `CurlMultiHandle` to send multiple requests concurrently. Fetching 20 movies from TMDB takes ~230ms parallel vs ~2000ms serial.

**Q: Can I use my own HTTP client?**

A: Yes. Implement `ClientAdapterInterface` and register it as a service. See `src/Pricing/Infrastructure/Http/CsvClientAdapter.php` for an example (parses CSV instead of JSON). Stripe's form-encoded style is handled by the engine's own built-in adapter (`app.client.stripe`), not a custom one in this repo.

**Q: How do I handle timeouts?**

A: The middleware pipeline catches them:

```php
class RetryMiddleware extends AbstractClientMiddleware
{
    // Retries with exponential backoff
    // Logs timeout errors
    // Falls back gracefully
}
```

---

## Real-Time & Webhooks

**Q: How does Mercure work?**

A: In general, it's a WebSocket/SSE hub for real-time updates — the backend publishes via `HubInterface::publish(new Update(topics: ..., data: ...))`, and a subscribed browser gets the update instantly via `EventSource`.

**In this repo specifically**, that mechanism is only used by a standalone demo page (`public/mercure-demo.html`, served by `MercureUpdateController`) — a leftover from an earlier, unrelated prototype (its topics are named `admin/payments`, `admin/transactions`; the page's own `<title>` still says "TransactionEngine"). It is **not** used for payment confirmations or request metrics anywhere in the actual Catalog, Billing, or Tour code — those flows don't publish to Mercure at all.

**Q: Can I test webhooks locally?**

A: Yes, use Stripe's test events:
```bash
curl -X POST http://localhost:8080/webhook/stripe \
  -H "Content-Type: application/json" \
  -d '{...webhook payload...}'
```

Or use ngrok to expose your local server to Stripe:
```bash
ngrok http 8080
# Register http://xxx.ngrok.io/webhook/stripe in Stripe dashboard
```

**Q: Is the webhook endpoint secure?**

A: Yes. It verifies HMAC signature + timestamp. Only Stripe webhooks (with valid signature) are accepted.

---

## Deployment

**Q: Can I deploy this to production?**

A: Yes. Follow [Deployment](Deployment). Key steps:
1. Create `.env.local` with production secrets
2. Run `composer install --no-dev --optimize-autoloader`
3. Set up Nginx with `docker/nginx.conf` as reference
4. Set up HTTPS (Let's Encrypt)
5. Configure CI/CD for auto-deploy on git push

**Q: What about database backups?**

A: Not needed (no database). Backup `.env.local` (stores secrets).

**Q: How much server capacity do I need?**

A: Minimal:
- t3.small (1 vCPU, 2GB RAM) is enough for < 100 requests/min
- t3.medium (2 vCPU, 4GB RAM) for < 1000 requests/min
- Add Redis for caching if scaling further

---

## Performance

**Q: How fast is the app?**

A: Metrics:
- /en/store: ~300-600ms for 20 movies in parallel (vs ~4000ms doing them serially)
- Tests: 169 tests, 638 assertions
- CI/CD: ~2min (8 jobs)

**Q: How many concurrent requests can it handle?**

A: Depends on PHP-FPM pool size — no specific tuning has been done for this demo.

There is **no async worker to scale into**: `config/packages/messenger.yaml` only configures the `sync://` transport (no queue). `bin/console messenger:consume async` would fail — there's no `async` transport to consume.

---

## Contributing

**Q: I found a bug. How do I report it?**

A: Open an issue on [GitHub](https://github.com/CarlosGude/integrationEngine-demo/issues).

**Q: Can I submit a PR?**

A: Yes! See [Contributing](Contributing) for workflow.

**Q: What can I contribute?**

A: Examples:
- New integration (Shopify, Twilio, Slack)
- Better error handling
- Performance improvements
- Documentation
- Tests for edge cases

---

**[← Back to Home](Home)**
