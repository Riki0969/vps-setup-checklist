# 8. Backups (3-2-1)

[← Reverse proxy and HTTPS](07-reverse-proxy-ssl.md) · [Index](../README.md) · [Next: Monitoring →](09-monitoring.md)

**Goal:** be able to rebuild the server and its data after a mistake, a compromise or a provider failure.

> ⚡ **Automated by** [docker-nginx-ssl-stack](https://github.com/riccardocosta-dev/docker-nginx-ssl-stack) (`scripts/backup-volumes.sh`) and [python-automation-toolkit](https://github.com/riccardocosta-dev/python-automation-toolkit) (`folder_backup.py`)

## 8.1 The 3-2-1 rule

- **3** copies of the data
- on **2** different media/systems
- **1** off-site (different provider or region)

A typical small-business VPS implementation:

| Layer | What | Frequency | Retention |
|-------|------|-----------|-----------|
| 1. Provider snapshots | Whole disk | Daily/weekly (provider feature) | 7 |
| 2. Local application backup | Docker volumes, databases | Nightly | 14 days |
| 3. Off-site copy | Layer 2 archives → S3-compatible storage or SFTP | Nightly | 30 days |

> Provider snapshots alone are not enough: they live with the same provider and account as the server.

## 8.2 What to back up

- Docker volumes (app data, uploads, certificates)
- Databases, **dumped** rather than copied while running: `docker compose exec db pg_dump -U app app > app.sql`
- `.env` files and compose files (store secrets encrypted)
- `/etc` customisations, if not recreated by scripts

## 8.3 Local backups of Docker volumes

```bash
sudo crontab -e
0 3 * * * /opt/docker-nginx-ssl-stack/scripts/backup-volumes.sh --dest /var/backups/webstack --keep 14 --pause
```

Each archive gets a SHA-256 checksum and is integrity-tested; old archives are rotated automatically.

## 8.4 Off-site copy

```bash
30 3 * * * /opt/python-automation-toolkit/.venv/bin/python /opt/python-automation-toolkit/scripts/folder_backup.py \
  /var/backups/webstack -d s3://acme-backups/web01 --keep 30 --log-file /var/log/folder_backup.log
```

Use a storage key that can **write but not delete** where the provider supports it (or bucket versioning / object lock): if the server is compromised, the attacker cannot wipe your backups.

## 8.5 Test the restore (mandatory)

During setup, and then every few months:

```bash
docker compose stop app
./scripts/restore-volume.sh /var/backups/webstack/webstack_app-data/<latest>.tar.gz webstack_app-data
docker compose start app
```

Write down the date of the last successful restore test in the [handover checklist](../CHECKLIST.md).

## ✅ Verify

```bash
ls -lh /var/backups/webstack/*/ | tail
tail -n 5 /var/backups/webstack/backup.log
tail -n 5 /var/log/folder_backup.log      # "Backup OK"
```

[← Reverse proxy and HTTPS](07-reverse-proxy-ssl.md) · [Index](../README.md) · [Next: Monitoring →](09-monitoring.md)
