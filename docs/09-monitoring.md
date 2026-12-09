# 9. Monitoring and alerts

[← Backups](08-backups.md) · [Index](../README.md) · [Next: Handover and maintenance →](10-maintenance.md)

**Goal:** find out about problems before the client (or their customers) do.

> ⚡ **Automated by** [python-automation-toolkit](https://github.com/riccardocosta-dev/python-automation-toolkit) (`site_monitor.py`)

## 9.1 Uptime alerts on Telegram

Check every public URL and get a message when it goes down and when it recovers:

```bash
cat > /opt/python-automation-toolkit/sites.txt <<'EOF'
https://app.example.com
https://shop.example.com Add to cart
EOF

*/5 * * * * cd /opt/python-automation-toolkit && .venv/bin/python scripts/site_monitor.py -f sites.txt --once
```

The optional keyword (`Add to cart`) catches broken deploys that still return HTTP 200.

> Run the monitor from a **different machine** than the one you monitor (another VPS, a Raspberry Pi at home, or an external service like UptimeRobot / Uptime Kuma): a server that is down cannot report that it is down.

## 9.2 Disk space alert

Full disks are the most common cause of "the site stopped working". A minimal cron check that reuses the same Telegram bot:

```bash
sudo tee /usr/local/bin/disk-alert > /dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
source /opt/python-automation-toolkit/.env
usage=$(df --output=pcent / | tail -1 | tr -dc '0-9')
if (( usage >= 80 )); then
  curl -fsS "https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage" \
    -d chat_id="${TELEGRAM_CHAT_ID}" -d text="⚠️ $(hostname): disk at ${usage}%" > /dev/null
fi
EOF
sudo chmod 700 /usr/local/bin/disk-alert
echo '0 * * * * root /usr/local/bin/disk-alert' | sudo tee /etc/cron.d/disk-alert
```

## 9.3 Useful commands for a quick health check

```bash
uptime                                   # load average
free -h                                  # memory and swap
df -h / && sudo du -xh / --max-depth=2 2>/dev/null | sort -h | tail
docker stats --no-stream                 # per-container CPU/RAM
sudo journalctl -p err -S today          # errors since midnight
sudo fail2ban-client status sshd         # banned IPs
[ -f /var/run/reboot-required ] && echo "Reboot required"
```

## 9.4 Going further

For several servers, a dashboard pays off: **Netdata** (zero-config, real-time), **Uptime Kuma** (self-hosted status page), or **Prometheus + Grafana** (metrics and alert rules at scale).

[← Backups](08-backups.md) · [Index](../README.md) · [Next: Handover and maintenance →](10-maintenance.md)
