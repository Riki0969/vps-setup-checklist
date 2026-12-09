# 2. Sudo user and SSH keys

[← Initial access](01-initial-access.md) · [Index](../README.md) · [Next: Firewall →](03-firewall.md)

**Goal:** stop using root, log in only with SSH keys, and reduce the noise from bots scanning port 22.

> ⚡ **Automated by** [linux-server-hardening](https://github.com/riccardocosta-dev/linux-server-hardening): `sudo ./harden.sh --user deploy -K key.pub -p 2222`

## 2.1 Create the admin user

```bash
adduser deploy                 # set a strong password: it is used for sudo only
usermod -aG sudo deploy
```

## 2.2 Install your SSH key for the user

From your computer:

```bash
$ ssh-copy-id -i ~/.ssh/id_ed25519.pub deploy@SERVER_IP
```

Or, if root already has your key, copy it on the server:

```bash
install -d -m 700 -o deploy -g deploy /home/deploy/.ssh
install -m 600 -o deploy -g deploy /root/.ssh/authorized_keys /home/deploy/.ssh/authorized_keys
```

**Test it now, in a new terminal:** `ssh deploy@SERVER_IP` and then `sudo whoami` (must print `root`).

## 2.3 Harden the SSH daemon

Use a drop-in file instead of editing `sshd_config`, so package upgrades never overwrite your changes:

```bash
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf > /dev/null <<'EOF'
Port 2222
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
EOF
```

> **Why `00-`?** sshd keeps the **first** value it reads for each option. Many VPS images ship `50-cloud-init.conf` with `PasswordAuthentication yes`; a file sorted before it wins.

Validate, then apply:

```bash
sudo sshd -t && sudo systemctl restart ssh
# Ubuntu 22.10+ with socket activation, when changing the port:
sudo systemctl daemon-reload && sudo systemctl restart ssh.socket
```

> ⚠️ If you changed the port, **open it in the firewall first** (next step) if UFW is already active. Keep your current session open.

## 2.4 Test from a second terminal

```bash
$ ssh -p 2222 deploy@SERVER_IP            # must work
$ ssh -p 2222 root@SERVER_IP              # must be refused
$ ssh -p 2222 -o PubkeyAuthentication=no deploy@SERVER_IP   # must be refused (no password login)
```

Add a shortcut on your computer (`~/.ssh/config`):

```text
Host web01
    HostName SERVER_IP
    User deploy
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

Now `ssh web01` is all you need.

## ✅ Verify

```bash
sudo sshd -T | grep -Ei '^(port|permitrootlogin|passwordauthentication|kbdinteractiveauthentication) '
# port 2222
# permitrootlogin no
# passwordauthentication no
# kbdinteractiveauthentication no
```

[← Initial access](01-initial-access.md) · [Index](../README.md) · [Next: Firewall →](03-firewall.md)
