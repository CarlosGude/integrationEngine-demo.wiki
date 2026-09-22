# Contributing

Contributions welcome! Here's how to get started.

## Development Setup

```bash
git clone https://github.com/CarlosGude/integrationEngine-demo.git
cd integrationEngine-demo
composer install
docker compose up -d --wait
```

## Workflow

**1. Create a branch:**
```bash
git checkout -b feature/my-feature
```

**2. Make changes and test:**
```bash
make test   # Run tests
make cs-fix # Fix code style
make stan   # Check static analysis
make deptrac # Validate architecture
```

**3. Commit (squash related changes):**
```bash
git commit -m "feature: add Zapier integration

Implement GetWebhook action for Zapier API.
- Parse JSON webhook payload
- Validate signature
- Dispatch event to Billing listener

Tests: 2 new, all 65 passing"
```

**4. Push and open PR:**
```bash
git push origin feature/my-feature
```
Then open PR on GitHub.

## Code Standards

- **Style:** PHP-CS-Fixer (run `make cs-fix`)
- **Types:** PHPStan level max (run `make stan`)
- **Architecture:** Deptrac (run `make deptrac`)
- **Tests:** 65+ passing (run `make test`)

## What to Contribute

### Easy (good for first-time contributors)
- Fix typos in docs
- Add a test case
- Improve error messages
- Add examples to README

### Medium
- Add a new integration (Shopify, Twilio, etc.)
- Write middleware (circuit breaker, caching, etc.)
- Improve resilience patterns

### Hard
- Parallel request optimizations
- Performance benchmarking
- Infrastructure improvements

## Review Process

1. **CI/CD must pass:** All 8 jobs green
2. **Code review:** At least one approval
3. **Tests:** Coverage must not decrease
4. **Docs:** Update if behavior changed

## Questions?

- Check [FAQ](FAQ) for common issues
- Ask in GitHub discussions
- Read [Architecture](Architecture) for design patterns

---

**[← Back to Home](Home)**
