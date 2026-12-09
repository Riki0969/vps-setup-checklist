# 5. Automatic security updates

[← fail2ban](04-fail2ban.md) · [Index](../README.md) · [Next: Docker →](06-docker.md)

**Goal:** security patches are installed every day without anyone logging in.

> ⚡ **Automated by** [linux-server-hardening](https://github.com/riccardocosta-dev/linux-server-hardening) (`--auto-reboot 03:30` to allow reboots)

## 5.1 Enable unattended-upgrades

```bash
sudo apt install -y unattended-upgrades apt-listchanges
sudo tee /etc/apt/apt.conf.d/20auto-upgrades > /dev/null <<'EOF'
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
APT::Periodic::AutocleanInterval "7";
EOF
```

By default only the **security** repository is upgraded automatically, which is the right balance for production: low risk of breaking changes, no unpatched CVEs.

## 5.2 Reboot policy

Kernel and libc updates need a reboot to take effect. Agree with the client on one of:

| Policy | Setting | Good for |
|--------|---------|----------|
| Automatic at night | `Automatic-Reboot "true"` + `Automatic-Reboot-Time "03:30"` | Single servers where 1 minute of night downtime is fine |
| Manual | `Automatic-Reboot "false"` + monitoring of `/var/run/reboot-required` | Servers with strict uptime requirements |

```bash
sudo tee /etc/apt/apt.conf.d/52unattended-upgrades-local > /dev/null <<'EOF'
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "03:30";
EOF
```

## ✅ Verify

```bash
sudo unattended-upgrade --dry-run --debug 2>&1 | tail -5
systemctl list-timers apt-daily-upgrade.timer
less /var/log/unattended-upgrades/unattended-upgrades.log
```

[← fail2ban](04-fail2ban.md) · [Index](../README.md) · [Next: Docker →](06-docker.md)
