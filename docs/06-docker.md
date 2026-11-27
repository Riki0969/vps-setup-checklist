# 6. Docker Engine

[← Automatic updates](05-automatic-updates.md) · [Index](../README.md) · [Next: Reverse proxy and HTTPS →](07-reverse-proxy-ssl.md)

**Goal:** install Docker from the official repository, with sane defaults for logs and security.

## 6.1 Install from Docker's repository

The `docker.io` package in the distro repositories is often outdated. Use Docker's official repository (instructions for Ubuntu; for Debian replace `ubuntu` with `debian`):

```bash
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## 6.2 Run Docker without sudo

```bash
sudo usermod -aG docker deploy      # log out and back in afterwards
```

> ⚠️ Membership in the `docker` group is **equivalent to root** on the host. Only give it to admins.

## 6.3 Log rotation and defaults

Without limits, container logs can fill the disk. Set global defaults:

```bash
sudo tee /etc/docker/daemon.json > /dev/null <<'EOF'
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" },
  "live-restore": true,
  "no-new-privileges": true
}
EOF
sudo systemctl restart docker
```

- `live-restore`: containers keep running while the Docker daemon is upgraded.
- `no-new-privileges`: processes in containers cannot gain privileges via setuid binaries.

## 6.4 Container hygiene

- Pin image versions (`nginx:1.27`, not `nginx:latest`) and update them deliberately (Dependabot/Renovate).
- Run apps as a non-root user (`USER` in the Dockerfile).
- Use `read_only: true` and `tmpfs` where possible.
- Keep secrets in `.env` files that are **git-ignored**, or Docker secrets.
- Publish only the reverse proxy ports (see [the Docker/UFW caveat](03-firewall.md#32-docker-and-ufw-an-important-caveat)).
- Clean up periodically: `docker system prune -af --filter "until=168h"`.

## ✅ Verify

```bash
docker version --format '{{.Server.Version}}'
docker compose version
docker run --rm hello-world
docker info --format '{{.LoggingDriver}} {{.LiveRestoreEnabled}}'   # json-file true
```

[← Automatic updates](05-automatic-updates.md) · [Index](../README.md) · [Next: Reverse proxy and HTTPS →](07-reverse-proxy-ssl.md)
