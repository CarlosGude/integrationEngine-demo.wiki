# IntegrationEngine Demo Wiki

Welcome to the **IntegrationEngine Demo** project wiki. This project demonstrates best practices for multi-protocol API integrations using the [IntegrationEngine](https://github.com/CarlosGude/integrationEngine) Symfony bundle.

## 🚀 Quick Links

- **[Getting Started](Getting-Started)** — Set up and run the demo in 5 minutes
- **[Architecture](Architecture)** — System design, layers, and patterns
- **[API Integrations](API-Integrations)** — How TMDB, Stripe, Countries, and Supplier integrations work
- **[Deployment](Deployment)** — Production deployment guide
- **[Contributing](Contributing)** — Development workflow and conventions
- **[FAQ](FAQ)** — Common questions and troubleshooting

## 📊 Project Status

**Version:** v1.0.0  
**Framework:** Symfony 7.4 LTS  
**PHP:** 8.4  
**IntegrationEngine:** v7.0+

### Quality Metrics

| Metric | Value |
|--------|-------|
| Tests | 65 ✅ |
| CI Jobs | 8 (comprehensive pipeline) |
| Code Quality | PHPStan level max, 0 violations |
| Architecture | Deptrac 0 violations |
| Coverage | 224 test assertions |
| Packages | 113 (production only, no dev-dependencies shipped) |
| Integrations | 4 protocols (REST, CSV, GraphQL, Webhooks) |
| Parallelism | 5-13x speedup on concurrent requests |

## 🎯 What This Demo Shows

### Multi-Protocol Integration
- **TMDB** (REST) — Movie database API
- **Supplier** (CSV) — Product pricing
- **Countries** (GraphQL) — Geographic data
- **Stripe** (Webhooks) — Payment processing

### IntegrationEngine Patterns
- Middleware pipeline architecture
- Type-safe request/response mapping
- Error resilience (retry, circuit breaker)
- Parallel request batching
- Rate limiting
- Webhook verification (HMAC)

### Production Ready
- Full test coverage (65 tests, 224 assertions)
- PHPStan max level static analysis
- Deptrac architecture governance
- Docker multi-stage build
- Reproducible composer.lock
- CI/CD pipeline (8 jobs)

## 🗂️ Project Structure

```
src/
├── Catalog/              Movie domain (TMDB integration)
├── Billing/              Payment processing (Stripe)
├── Pricing/              Price calculations (Supplier CSV)
├── Tour/                 Interactive guide logic
├── Shared/               Infrastructure & middleware
├── Integrations/         4 protocol adapters
└── Controller/           HTTP entry points

tests/                    65 tests (unit + functional)
config/                   Symfony bundle configuration
docker/                   Container setup
docs/                     Full documentation suite
```

## 🔑 Key Decisions (T-11)

**No persistence layer** — Doctrine and EasyAdmin removed because:
- Demo focuses on API *integration*, not data storage
- No admin CRUD needed (tour is the interface)
- Cleaner codebase (21 fewer packages)
- In-memory event transport for demo events

This is intentional. Use this demo to learn IntegrationEngine, not as a template for apps that need a database.

## 📚 Documentation

**Developers:**
- [Getting Started](Getting-Started) — Local setup
- [Architecture](Architecture) — Design & patterns
- [API Integrations](API-Integrations) — How integrations work
- [Contributing](Contributing) — Development workflow

**Operators:**
- [Deployment](Deployment) — VPS setup, monitoring, CI/CD

**Everyone:**
- [FAQ](FAQ) — Common questions
- Live tour at `/en/store` (REST + WebSockets)

## 🔗 External Links

- **[GitHub Repo](https://github.com/CarlosGude/integrationEngine-demo)**
- **[IntegrationEngine Bundle](https://github.com/CarlosGude/integrationEngine)**
- **[TASKS.md](../blob/main/TASKS.md)** — 23 issues, 13 resolved
- **[Release Notes](../blob/main/docs/RELEASE-NOTES.md)** — v1.0.0 changelog

---

**Last Updated:** 2026-09-22 | **License:** MIT
