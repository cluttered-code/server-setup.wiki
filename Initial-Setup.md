# Initial Setup

## Root Login

```bash
ssh root@<SERVER_IP_OR_URL>
```

## Create User With Root Privileges

```bash
adduser deploy
usermod -aG sudo deploy
```
**Save password for future sudo commands**

## Logout of Root

```bash
exit
```

## Setup Public Key Authenticaton

```bash
ssh-keygen # Leave passphrase blank
ssh-copy-id deploy@<SERVER_IP_OR_URL>
```
**Save keys to share with other admins**

## Login as 'deploy'

```bash
ssh deploy@<SERVER_IP_OR_URL>
```
**Should work without password**

## Disable Password Authentication

```bash
sudo nano /etc/ssh/sshd_config
```

**Change lines**
```bash
PermitRootLogin no
PasswordAuthentication no
```

## Restart SSH

```bash
sudo systemctl reload sshd
```

## Enable Firewall

```bash
sudo ufw allow OpenSSH
sudo ufw enable
```