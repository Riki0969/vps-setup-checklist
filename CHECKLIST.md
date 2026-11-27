# VPS Handover Checklist

Server: `________________`  IP: `________________`  Provider: `________________`
OS: `________________`  Date: `____/____/______`  Technician: `________________`

Tick each item **after verifying it**, not after running the command.

## 1. Access and base system
- [ ] Provider console / rescue access tested
- [ ] System fully updated (`apt update && apt full-upgrade`), rebooted if required
- [ ] Hostname set (`hostnamectl`) and `/etc/hosts` updated
- [ ] Timezone set (`timedatectl set-timezone Europe/Rome`) and NTP active
- [ ] Swap configured (if RAM ≤ 2 GB)

## 2. Users and SSH
- [ ] Non-root user created and in the `sudo` group
- [ ] SSH key login works for that user (tested from a second session)
- [ ] `PermitRootLogin no`
- [ ] `PasswordAuthentication no`
- [ ] SSH port: `______`
- [ ] Effective config verified with `sudo sshd -T`

## 3. Firewall
- [ ] UFW default: deny incoming, allow outgoing
- [ ] SSH rule present (rate limited) **before** enabling UFW
- [ ] Only required ports open: `________________`
- [ ] Provider-level firewall (if any) matches UFW rules
- [ ] External port scan shows only expected ports (`nmap -Pn SERVER_IP`)

## 4. fail2ban
- [ ] `sshd` jail enabled on the correct port
- [ ] `fail2ban-client status sshd` shows the jail active

## 5. Updates
- [ ] `unattended-upgrades` enabled
- [ ] Automatic reboot policy agreed with client: `________________`
- [ ] Dry run passes: `sudo unattended-upgrade --dry-run`

## 6. Docker
- [ ] Docker Engine + Compose plugin installed from the official repository
- [ ] Admin user in the `docker` group (understood: equivalent to root)
- [ ] Log rotation configured (`/etc/docker/daemon.json`)
- [ ] `docker run --rm hello-world` works

## 7. Web / HTTPS
- [ ] DNS `A`/`AAAA` records point to the server
- [ ] Reverse proxy running, HTTP redirects to HTTPS
- [ ] Valid certificate, auto-renewal in place
- [ ] SSL Labs grade A or better (https://www.ssllabs.com/ssltest/)

## 8. Backups
- [ ] Nightly local backup scheduled (time: `______`)
- [ ] Off-site copy scheduled (destination: `________________`)
- [ ] Retention: `______` days
- [ ] **Restore tested** on `____/____/______`

## 9. Monitoring
- [ ] Uptime monitor configured for every public URL
- [ ] Alert channel (Telegram / e-mail) tested
- [ ] Disk usage alert below 80%

## 10. Handover
- [ ] Credentials delivered via a password manager (never by e-mail or chat)
- [ ] Handover document delivered (access, ports, services, backup and restore procedure)
- [ ] Provider snapshot taken after setup
- [ ] Client knows how to reach support

Signature: ______________________
