# 7. Reverse proxy and HTTPS

[← Docker](06-docker.md) · [Index](../README.md) · [Next: Backups →](08-backups.md)

**Goal:** serve one or more web apps over HTTPS with certificates that renew themselves.

> ⚡ **Automated by** [docker-nginx-ssl-stack](https://github.com/riccardocosta-dev/docker-nginx-ssl-stack)

## 7.1 DNS first

Create an `A` record (and `AAAA` for IPv6) for each domain, pointing to `SERVER_IP`. Check propagation before requesting certificates:

```bash
$ dig +short app.example.com      # must print SERVER_IP
```

## 7.2 How the stack works

- **nginx-proxy** listens on 80/443 and watches Docker: when a container with `VIRTUAL_HOST=app.example.com` starts, it generates the Nginx config for it.
- **acme-companion** sees `LETSENCRYPT_HOST` on the same container and obtains a Let's Encrypt certificate via the HTTP-01 challenge, then renews it automatically.
- Your apps are never exposed directly: they only join the internal `proxy` network.

## 7.3 Deploy

```bash
git clone https://github.com/riccardocosta-dev/docker-nginx-ssl-stack.git
cd docker-nginx-ssl-stack
cp .env.example .env
nano .env                # DOMAIN=app.example.com, LETSENCRYPT_EMAIL=you@example.com
docker compose up -d --build
docker compose logs -f acme-companion
```

> **Tip:** test with the Let's Encrypt **staging** CA (`ACME_CA_URI` in `.env`) first. Production has rate limits (5 failed validations per hour per domain).

## 7.4 Adding more sites

Any container on the `proxy` network with these variables gets HTTPS automatically:

```yaml
environment:
  VIRTUAL_HOST: shop.example.com
  VIRTUAL_PORT: "3000"
  LETSENCRYPT_HOST: shop.example.com
networks: [proxy]
```

## Alternative: plain Nginx + Certbot (no Docker)

For a single non-containerised site:

```bash
sudo apt install -y nginx certbot python3-certbot-nginx
sudo certbot --nginx -d example.com -d www.example.com --redirect -m you@example.com --agree-tos
systemctl list-timers | grep certbot     # renewal timer installed automatically
```

## ✅ Verify

```bash
$ curl -sI http://app.example.com | head -3       # 301 redirect to https
$ curl -sI https://app.example.com | grep -i strict-transport-security
$ echo | openssl s_client -connect app.example.com:443 -servername app.example.com 2>/dev/null \
    | openssl x509 -noout -issuer -dates
```

Then run [SSL Labs](https://www.ssllabs.com/ssltest/): aim for grade **A**.

[← Docker](06-docker.md) · [Index](../README.md) · [Next: Backups →](08-backups.md)
