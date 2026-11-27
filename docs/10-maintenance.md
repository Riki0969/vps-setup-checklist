# 10. Handover and maintenance

[← Monitoring](09-monitoring.md) · [Index](../README.md)

**Goal:** leave the client with a server they understand, and a routine that keeps it healthy.

## 10.1 Handover document

Every server I deliver comes with a short document containing:

- Provider, plan, region, IP addresses, hostname
- How to log in (user, port, which keys are authorised)
- Open ports and why each one is open
- Running services / containers and where their config lives
- Backup schedule, destinations, retention, **date of the last restore test**
- How to restart services and where the logs are
- Who to contact for support

Credentials are shared through a password manager (Bitwarden Send, 1Password share), **never** by e-mail or chat.

Take a provider **snapshot** right after the handover: it is a known-good baseline.

## 10.2 Maintenance routine

| Frequency | Task |
|-----------|------|
| Daily (automatic) | Security updates, backups, uptime checks, certificate renewal |
| Weekly | Read alerts; check `journalctl -p err -S -7d`; check backup logs |
| Monthly | `apt full-upgrade` for non-security updates; update container images; `docker system prune`; review `fail2ban` and `ufw` rules; check disk growth |
| Quarterly | Test a restore; review users and SSH keys (remove ex-collaborators); check OS end-of-life dates |
| Yearly | Plan the next LTS upgrade; review provider plan vs. real usage |

## 10.3 Updating containers safely

```bash
cd /opt/docker-nginx-ssl-stack
./scripts/backup-volumes.sh --dest /var/backups/webstack --pause   # backup first
git pull                                                          # or edit image tags
docker compose pull && docker compose up -d --build
docker compose ps                                                 # all healthy?
docker image prune -f
```

## 10.4 Incident basics

If you suspect a compromise:

1. **Don't reboot or delete anything yet**: take a provider snapshot for analysis.
2. Restrict access (provider firewall: allow only your IP).
3. Check `last`, `journalctl -u ssh`, `/etc/passwd`, `~/.ssh/authorized_keys`, `crontab -l` for all users, unknown containers (`docker ps -a`).
4. Rebuild from a clean image + backups rather than "cleaning" a compromised server.
5. Rotate every credential that was on the server.

## ✅ Done

The server is secure, monitored, backed up and documented. Tick the last boxes in the [handover checklist](../CHECKLIST.md).

[← Monitoring](09-monitoring.md) · [Index](../README.md)
