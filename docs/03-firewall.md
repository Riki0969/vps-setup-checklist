# 3. Firewall (UFW)

[← Users and SSH](02-users-and-ssh.md) · [Index](../README.md) · [Next: fail2ban →](04-fail2ban.md)

**Goal:** deny everything incoming except the services you actually offer.

> ⚡ **Automated by** [linux-server-hardening](https://github.com/riccardocosta-dev/linux-server-hardening) (`-a 80/tcp -a 443/tcp` for extra ports)

## 3.1 Rules first, enable last

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 2222/tcp comment 'SSH'      # limit = max 6 connections / 30 s per IP
sudo ufw allow 80/tcp  comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
sudo ufw enable
```

> ⚠️ **Order matters:** if you enable UFW before allowing your SSH port, your session is cut and you need the provider console.

## 3.2 Docker and UFW: an important caveat

Docker writes its own iptables rules, and **ports published with `-p` / `ports:` bypass UFW**. A database started with `ports: ["5432:5432"]` is reachable from the internet even if UFW denies 5432.

Rules of thumb:

- Publish only the reverse proxy (80/443). Other containers talk over internal Docker networks.
- If a port must be published only locally, bind it to localhost: `"127.0.0.1:5432:5432"`.
- Always verify from the outside (below), not just with `ufw status`.

## 3.3 Provider firewall

Most providers (Hetzner Cloud Firewall, DigitalOcean Cloud Firewalls, AWS Security Groups) offer a network firewall in front of the VM. Use it as a **second layer** with the same rules: it also covers Docker-published ports.

## ✅ Verify

```bash
sudo ufw status verbose
```

```text
Status: active
Default: deny (incoming), allow (outgoing), disabled (routed)

To                         Action      From
--                         ------      ----
2222/tcp                   LIMIT IN    Anywhere                   # SSH
80/tcp                     ALLOW IN    Anywhere                   # HTTP
443/tcp                    ALLOW IN    Anywhere                   # HTTPS
```

From **another machine**:

```bash
$ nmap -Pn -p- --min-rate 2000 SERVER_IP     # only 80, 443 and 2222 should be open
```

[← Users and SSH](02-users-and-ssh.md) · [Index](../README.md) · [Next: fail2ban →](04-fail2ban.md)
