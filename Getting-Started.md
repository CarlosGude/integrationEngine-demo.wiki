# Getting Started

Get the demo running locally in **5 minutes**.

## Prerequisites

- **PHP 8.4+** with FPM
- **Docker & Docker Compose** (for full stack)
- **Composer 2.x**
- **Git**

## Option 1: Docker (Recommended)

**1. Clone the repo:**
```bash
git clone https://github.com/CarlosGude/integrationEngine-demo.git
cd integrationEngine-demo
```

**2. Copy environment file:**
```bash
cp .env .env.local
```

**3. Start the stack:**
```bash
docker compose up -d --wait
```

**4. Open in browser:**
- **App:** http://localhost:8080/en/
- **Tour:** http://localhost:8080/en/tour/the-problem

Both containers should be `healthy`. Check with:
```bash
docker compose ps
```

## Option 2: Local PHP

**1. Install dependencies:**
```bash
composer install
```

**2. Set up environment:**
```bash
cp .env .env.local
# Edit .env.local with your TMDB token if you want /en/store
```

**3. Start PHP dev server:**
```bash
symfony server:start
# or: php -S localhost:8000 -t public/
```

**4. Open http://localhost:8000/en/**

## Environment Variables

**Required (in `.env` or `.env.local`):**

| Variable | Purpose | Example |
|----------|---------|---------|
| `APP_SECRET` | Symfony session signing | generated |
| `MERCURE_JWT_SECRET` | WebSocket hub signing | any random string |
| `TMDB_ACCESS_TOKEN` | Movie data API | your token |
| `STRIPE_SECRET_KEY` | Payment API (testing) | `sk_test_*` |

**Get TMDB token:**
1. Visit https://www.themoviedb.org/settings/api
2. Create an application (free tier)
3. Copy your "API Read Access Token"
4. Paste in `.env.local`

Leave blank to use demo data (movies won't load from TMDB).

## Quick Tests

**Run the test suite (169 tests):**
```bash
make test
```

**Code quality checks:**
```bash
make cs          # Code style (PHP-CS-Fixer)
make stan        # Static analysis (PHPStan)
make deptrac     # Architecture validation (Deptrac)
```

**All quality gates at once:**
```bash
make qa
```

## Project Structure

- **`src/`** — Application code (4 integrations implemented: TMDB, Stripe, Supplier, Countries — only TMDB and Stripe are actually called from anywhere, see [FAQ](FAQ))
- **`tests/`** — 169 unit + functional tests
- **`config/`** — Symfony bundle configuration
- **`public/`** — Frontend assets (Twig templates)
- **`docs/`** — Full documentation suite

## Next Steps

- Read **[Architecture](Architecture)** to understand the design
- Explore **[API Integrations](API-Integrations)** to see how each protocol works
- Visit the **[FAQ](FAQ)** for common questions — including what the tour's "Run" button doesn't do yet
- Browse the tour at http://localhost:8080/en/tour/the-problem (real code snippets; "Run" is not yet implemented)

## Troubleshooting

**`make up` fails?**
```bash
docker compose config -q  # Validate YAML
docker compose ps         # Check service status
docker compose logs php   # See PHP errors
```

**Tests fail?**
```bash
composer update          # Update lock file
php bin/console cache:clear
make test
```

**TMDB endpoint returns nothing?**
- Check your `TMDB_ACCESS_TOKEN` is set in `.env.local`
- Verify it's a "Read" token (not a personal API key)
- Visit http://localhost:8080/en/store (not /en/browse)

---

**[← Back to Home](Home)** | **[Continue to Architecture →](Architecture)**
