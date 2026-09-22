# Deployment

Deploy to production VPS in 10 minutes.

## Quick Start

**1. Provision a VPS (DigitalOcean, AWS, Linode):**
- Ubuntu 24.04 LTS
- t3.small (1 vCPU, 2GB RAM) — enough for < 100 req/min
- 20GB SSD
- Public IP

**2. SSH in and install dependencies:**
```bash
ssh ubuntu@your-vps-ip

sudo apt update && sudo apt upgrade -y

# PHP 8.4
sudo add-apt-repository ppa:ondrej/php
sudo apt install -y php8.4-fpm php8.4-cli php8.4-curl php8.4-mbstring

# Composer
sudo apt install -y composer

# Nginx
sudo apt install -y nginx

# Certbot (HTTPS)
sudo apt install -y certbot python3-certbot-nginx
```

**3. Deploy app:**
```bash
cd /var/www
sudo git clone https://github.com/CarlosGude/integrationEngine-demo.git
cd integrationEngine-demo

sudo chown -R www-data:www-data .
sudo -u www-data composer install --no-dev --optimize-autoloader
```

**4. Create `.env.local` with secrets:**
```bash
sudo -u www-data nano .env.local
```

Paste (edit values):
```env
APP_ENV=prod
APP_DEBUG=0
APP_SECRET=your-generated-secret-key

MERCURE_JWT_SECRET=your-random-string
MERCURE_PUBLIC_URL=https://your-domain.com/.well-known/mercure

TMDB_ACCESS_TOKEN=your-tmdb-token
STRIPE_SECRET_KEY=sk_live_your_key
STRIPE_WEBHOOK_SECRET=whsec_your_secret
```

**5. Configure Nginx:**

Copy this to `/etc/nginx/sites-available/integration-engine`:
```nginx
upstream php_backend {
    server unix:/run/php/php8.4-fpm.sock;
}

server {
    listen 80;
    server_name your-domain.com www.your-domain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com www.your-domain.com;

    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    root /var/www/integrationEngine-demo/public;
    index index.php;

    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;

    location / {
        try_files $uri /index.php$is_args$args;
    }

    location ~ \.php$ {
        fastcgi_pass php_backend;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~* \.(js|css|png|jpg)$ {
        expires 365d;
        add_header Cache-Control "public, immutable";
    }
}
```

**6. Enable site and get HTTPS:**
```bash
sudo ln -s /etc/nginx/sites-available/integration-engine /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

sudo certbot certonly --nginx -d your-domain.com -d www.your-domain.com
```

**7. Warm cache:**
```bash
sudo -u www-data php bin/console cache:warmup --env=prod
```

**Done!** Visit `https://your-domain.com/en/`

## CI/CD Automation

To auto-deploy on `git push`:

**1. Create `.github/workflows/deploy.yml`:**
```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy via SSH
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.DEPLOY_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.DEPLOY_KEY }}
          script: |
            cd /var/www/integrationEngine-demo
            git pull origin main
            composer install --no-dev --optimize-autoloader
            php bin/console cache:clear --env=prod
            php bin/console cache:warmup --env=prod
            sudo systemctl reload php8.4-fpm
            sudo systemctl reload nginx
```

**2. Add GitHub secrets:**
- `DEPLOY_HOST` — VPS IP
- `DEPLOY_USER` — SSH user (ubuntu)
- `DEPLOY_KEY` — SSH private key

Now every push to `main` auto-deploys!

## Monitoring

**Check app health:**
```bash
curl -s https://your-domain.com/en/store | grep -q "movies" && echo "OK" || echo "FAIL"
```

**View logs:**
```bash
sudo tail -f /var/www/integrationEngine-demo/var/log/prod.log
sudo tail -f /var/log/nginx/access.log
```

**Backup `.env.local`:**
```bash
sudo cp /var/www/integrationEngine-demo/.env.local /backups/.env.local.bak
```

## Troubleshooting

**502 Bad Gateway**
→ PHP-FPM not running: `sudo systemctl restart php8.4-fpm`

**500 Internal Error**
→ Check logs: `tail -f var/log/prod.log`

**TMDB movies not loading**
→ Verify `TMDB_ACCESS_TOKEN` in `.env.local`

**Webhooks not working**
→ Set `STRIPE_WEBHOOK_SECRET` correctly in Stripe dashboard

---

**[← Back to Home](Home)** | **See full guide in [docs/DEPLOYMENT.md](../blob/main/docs/DEPLOYMENT.md)**
