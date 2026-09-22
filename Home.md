# IntegrationEngine Demo Wiki

Welcome to the **IntegrationEngine Demo** project wiki. This project shows how to wire the [IntegrationEngine](https://github.com/CarlosGude/integrationEngine) Symfony bundle into a real app, with a bilingual code tour built around it.

> **Read this first:** the tour's "Run" button doesn't execute anything yet (it's a stub), and only the TMDB (REST) and Stripe integrations are actually reachable from the running app — CSV (Supplier) and GraphQL (Countries) exist and are tested, but nothing calls them. See [FAQ](FAQ) for the details. This isn't hidden — it's the most important thing to know before exploring further.

## 🚀 Quick Links

- **[Getting Started](Getting-Started)** — Set up and run the demo in 5 minutes
- **[Architecture](Architecture)** — System design, layers, and patterns
- **[API Integrations](API-Integrations)** — How TMDB, Stripe, Countries, and Supplier integrations work
- **[Deployment](Deployment)** — Production deployment guide
- **[Contributing](Contributing)** — Development workflow and conventions
- **[FAQ](FAQ)** — Common questions and troubleshooting

## 📊 Project Status

**Version:** v1.0.0 tag, `main` ahead  
**Framework:** Symfony 7.4 LTS  
**PHP:** 8.4  
**IntegrationEngine:** `dev-main`, post-v7.0

### Quality Metrics

| Metric | Value |
|--------|-------|
| Tests | 169 ✅ |
| CI Jobs | 8 (comprehensive pipeline) |
| Code Quality | PHPStan level max, 0 violations |
| Architecture | Deptrac 0 violations |
| Coverage | 638 test assertions |
| Mutation score | MSI ≥ 58%, covered-code MSI ≥ 63% (raised incrementally) |
| Protocols implemented | 4 (REST, CSV, GraphQL, form-urlencoded) — 2 of 4 actually reachable, see caveat above |
| Parallelism | 5-13x speedup on concurrent requests (live in the storefront) |

## 🎯 What This Demo Shows

### Multi-Protocol Integration (implemented; reachability varies — see [FAQ](FAQ))
- **TMDB** (REST) — Movie database API. **Live**: powers `/en/store`.
- **Stripe** (form-urlencoded outbound + inbound webhook) — Payment processing. **Live, but CLI-only**: `bin/console billing:simulate-rental`.
- **Supplier** (CSV) — Product pricing. Implemented and unit-tested; not registered in the engine config, not called from anywhere.
- **Countries** (GraphQL) — Geographic data. Implemented, registered, and unit-tested; nothing calls it.

### IntegrationEngine Patterns
- Middleware pipeline architecture (rate limiting is live; retry/circuit-breaker exist but aren't wired into the pipeline)
- Type-safe request/response mapping
- Resilience code (retry, circuit breaker, fallback, chaos injection) — real, but only exercised via CLI
- Parallel request batching (`sendMany()`, live in the storefront)
- Webhook verification (HMAC) — live, but the resulting event is only logged today

### Quality Gates
- 169 tests, 638 assertions
- PHPStan max level static analysis
- Deptrac architecture governance
- Docker multi-stage build
- Reproducible composer.lock
- CI/CD pipeline (8 jobs)

## 🗂️ Project Structure

```
src/
├── Catalog/              Movie domain (TMDB integration) — live
├── Billing/              Payment processing (Stripe) — live via CLI only
├── Pricing/              Price calculations (Supplier CSV) — implemented, unreachable
├── Tour/                 Tour engine: YAML registry + snippet extractor
├── Shared/               Middleware, resilience, observability
├── Integrations/         Tmdb, Countries, Stripe, Supplier — Action/Mapper/Response
└── Controller/           HTTP entry points

tests/                    169 tests (unit + functional)
config/                   Symfony bundle configuration
docker/                   Container setup
docs/                     Full documentation suite
```

## 🔑 Key Decisions

**No persistence layer** — Doctrine and EasyAdmin removed, and never coming back:
- This is a tour of the engine, not a real rental business
- No admin CRUD needed (the tour is the interface)
- A payments/webhooks dashboard with a couple of test rows would just show hollow statistics
- `sync://` Messenger transport — no queue, nothing to reconcile

This is intentional (see `docs/TAREAS.md`'s "Decisiones de alcance" in the repo). Use this demo to learn IntegrationEngine patterns, not as a template for apps that need a database.

## 📚 Documentation

**Developers:**
- [Getting Started](Getting-Started) — Local setup
- [Architecture](Architecture) — Design & patterns
- [API Integrations](API-Integrations) — How integrations work
- [Contributing](Contributing) — Development workflow

**Operators:**
- [Deployment](Deployment) — VPS setup reference (not executed against a live host)

**Everyone:**
- [FAQ](FAQ) — Common questions, including what doesn't work yet
- Storefront at `/en/store`, tour at `/en/tour/the-problem`

## 🔗 External Links

- **[GitHub Repo](https://github.com/CarlosGude/integrationEngine-demo)**
- **[IntegrationEngine Bundle](https://github.com/CarlosGude/integrationEngine)**
- **[PLAN.md](../blob/main/PLAN.md)** — the actual source of truth for current status and open items
- **[Release Notes](../blob/main/docs/RELEASE-NOTES.md)** — v1.0.0 changelog

---

**Last Updated:** 2026-09-22 | **License:** MIT
