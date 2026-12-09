# VPS Setup Checklist

![Ubuntu | Debian](https://img.shields.io/badge/Ubuntu%20%7C%20Debian-guide-E95420?logo=ubuntu&logoColor=white)
![Docs](https://img.shields.io/badge/docs-markdown-000000?logo=markdown)
![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

**My step-by-step procedure to take a brand-new Linux VPS from "root + password" to a secure, monitored, backed-up production server.**

This is the exact process I follow for every client server. Each step explains **what** to do, **why** it matters, and **how to verify** it worked. Most steps are automated by my other repositories, linked where they apply.

> Applies to **Ubuntu 22.04 / 24.04 LTS** and **Debian 12 / 13** on any provider (Hetzner, DigitalOcean, OVH, Linode/Akamai, Vultr, AWS Lightsail, Contabo...).

![Overview](docs/screenshots/overview.svg)

---

## The procedure at a glance

| # | Step | Time | Automated by |
|---|------|------|--------------|
| 1 | [Initial access and system update](docs/01-initial-access.md) | 5 min | |
| 2 | [Sudo user and SSH keys](docs/02-users-and-ssh.md) | 10 min | [linux-server-hardening](https://github.com/riccardocosta-dev/linux-server-hardening) |
| 3 | [Firewall (UFW)](docs/03-firewall.md) | 5 min | [linux-server-hardening](https://github.com/riccardocosta-dev/linux-server-hardening) |
| 4 | [Brute-force protection (fail2ban)](docs/04-fail2ban.md) | 5 min | [linux-server-hardening](https://github.com/riccardocosta-dev/linux-server-hardening) |
| 5 | [Automatic security updates](docs/05-automatic-updates.md) | 5 min | [linux-server-hardening](https://github.com/riccardocosta-dev/linux-server-hardening) |
| 6 | [Docker Engine](docs/06-docker.md) | 10 min | |
| 7 | [Reverse proxy and HTTPS](docs/07-reverse-proxy-ssl.md) | 15 min | [docker-nginx-ssl-stack](https://github.com/riccardocosta-dev/docker-nginx-ssl-stack) |
| 8 | [Backups (3-2-1)](docs/08-backups.md) | 15 min | [docker-nginx-ssl-stack](https://github.com/riccardocosta-dev/docker-nginx-ssl-stack), [python-automation-toolkit](https://github.com/riccardocosta-dev/python-automation-toolkit) |
| 9 | [Monitoring and alerts](docs/09-monitoring.md) | 10 min | [python-automation-toolkit](https://github.com/riccardocosta-dev/python-automation-toolkit) |
| 10 | [Handover and maintenance](docs/10-maintenance.md) | 10 min | |

**Total: about 90 minutes** for a fully configured server, most of it verification.

A printable, tick-box version for the handover to the client is in **[CHECKLIST.md](CHECKLIST.md)**.

## Fast track (automated)

If you just want the result, these commands cover steps 2 to 8:

```bash
# Steps 2-5: hardening (run as root on the new server)
git clone https://github.com/riccardocosta-dev/linux-server-hardening.git
sudo ./linux-server-hardening/harden.sh --user deploy -K /root/deploy.pub -p 2222 -a 80/tcp -a 443/tcp

# Step 6: Docker (as the new user, after logging in again)
curl -fsSL https://get.docker.com | sudo sh && sudo usermod -aG docker deploy

# Steps 7-8: reverse proxy, HTTPS, volume backups
git clone https://github.com/riccardocosta-dev/docker-nginx-ssl-stack.git && cd docker-nginx-ssl-stack
cp .env.example .env && nano .env && docker compose up -d --build
```

The guide below explains every one of those steps, so you know exactly what changed on your server.

## Principles

1. **Never lock yourself out.** Every change to SSH or the firewall is tested from a *second* session before closing the first.
2. **Least privilege.** No daily work as root; services run as unprivileged users or in containers.
3. **Small attack surface.** Only the ports you need are open; everything else is denied by default.
4. **Automate the boring parts.** Security updates, certificate renewal and backups must not depend on someone remembering.
5. **A backup you have never restored is not a backup.** Restores are tested during setup.
6. **Write it down.** Every server gets a handover document with access details, open ports and procedures.

## Conventions used in this guide

| Placeholder | Meaning |
|-------------|---------|
| `SERVER_IP` | Public IP of your VPS |
| `deploy` | Name of the admin user (choose your own) |
| `2222` | SSH port (any unused port; `22` is also fine with keys-only auth) |
| `example.com` | Your domain |

Commands prefixed with `$` run on **your computer**, commands without a prefix run **on the server**.

## About

I'm a System Administration & Cybersecurity student offering VPS setup, Docker deployments and Python automation as a freelancer.
Need this done for your server? Contact me on [Fiverr](https://www.fiverr.com/matrix0393) or [Upwork](https://www.upwork.com/freelancers/~01a4c7bf7079392d3d).

## License

[MIT](LICENSE). Use it, adapt it, share it.
