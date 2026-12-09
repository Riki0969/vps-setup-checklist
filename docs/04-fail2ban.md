# 4. Brute-force protection (fail2ban)

[← Firewall](03-firewall.md) · [Index](../README.md) · [Next: Automatic updates →](05-automatic-updates.md)

**Goal:** automatically ban IPs that repeatedly fail to authenticate.

> ⚡ **Automated by** [linux-server-hardening](https://github.com/riccardocosta-dev/linux-server-hardening)

With key-only SSH, brute force cannot succeed, but fail2ban still cuts log noise and resource waste, and protects any other service you add later (web logins, mail).

## 4.1 Install

```bash
sudo apt install -y fail2ban python3-systemd
```

## 4.2 Configure the SSH jail

Never edit `jail.conf`: put overrides in `jail.d/`.

```bash
sudo tee /etc/fail2ban/jail.d/sshd.local > /dev/null <<'EOF'
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
banaction = ufw
backend  = systemd

[sshd]
enabled = true
port    = 2222
mode    = aggressive
EOF
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
```

> **Why `backend = systemd`?** Debian 12+ no longer writes `/var/log/auth.log` by default; SSH logs only go to the journal.
> **Why `mode = aggressive`?** It also catches scanners that disconnect before authenticating.

Optional: make repeat offenders stay out longer with the `recidive` jail:

```ini
[recidive]
enabled  = true
bantime  = 1w
findtime = 1d
```

## ✅ Verify

```bash
sudo fail2ban-client status sshd
```

```text
Status for the jail: sshd
|- Filter
|  |- Currently failed: 2
|  `- Total failed:     57
`- Actions
   |- Currently banned: 3
   `- Banned IP list:   203.0.113.7 198.51.100.23 192.0.2.44
```

Unban yourself if needed: `sudo fail2ban-client set sshd unbanip YOUR_IP`.

[← Firewall](03-firewall.md) · [Index](../README.md) · [Next: Automatic updates →](05-automatic-updates.md)
