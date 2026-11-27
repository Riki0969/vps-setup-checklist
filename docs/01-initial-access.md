# 1. Initial access and system update

[← Index](../README.md) · [Next: Users and SSH →](02-users-and-ssh.md)

**Goal:** log in for the first time, bring the system up to date and set the basics (hostname, timezone, swap).

## 1.1 Before you start

- Note the server IP and the root password (or SSH key) from the provider panel.
- Locate the provider's **web console / rescue mode**. If you ever lock yourself out of SSH, it is your way back in.
- On providers that allow it, add your **SSH public key at creation time**: the server then starts with key-only root access.

Don't have a key yet? Create one on your computer:

```bash
$ ssh-keygen -t ed25519 -C "you@laptop"
$ cat ~/.ssh/id_ed25519.pub        # this is the PUBLIC key you can share
```

> **Why ed25519?** Short keys, fast, and secure by modern standards. Never share the file without `.pub`.

## 1.2 First login

```bash
$ ssh root@SERVER_IP
```

Check what you are working with:

```bash
cat /etc/os-release | head -3
nproc; free -h; df -h /
```

## 1.3 Update everything

```bash
apt update && apt full-upgrade -y
apt autoremove -y
[ -f /var/run/reboot-required ] && reboot
```

> **Why first?** Fresh images are often weeks or months old. Patching before exposing services closes known vulnerabilities.

## 1.4 Hostname and timezone

```bash
hostnamectl set-hostname web01
sed -i "s/^127.0.1.1.*/127.0.1.1 web01/" /etc/hosts
timedatectl set-timezone Europe/Rome
timedatectl            # "System clock synchronized: yes"
```

Correct time matters: logs, TLS certificates, 2FA codes and fail2ban windows all depend on it.

## 1.5 Swap (small servers)

On VPS with 2 GB of RAM or less, a swap file prevents the kernel OOM killer from stopping your database during peaks:

```bash
fallocate -l 2G /swapfile
chmod 600 /swapfile
mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
echo 'vm.swappiness=10' > /etc/sysctl.d/99-swap.conf && sysctl --system
```

## ✅ Verify

```bash
apt list --upgradable 2>/dev/null | wc -l   # 1 (just the header line)
hostnamectl | grep hostname
swapon --show
```

[← Index](../README.md) · [Next: Users and SSH →](02-users-and-ssh.md)
