# Gitlab CE Setup
## Hardware Requirements

**Recommended**
* **CPU:** 2 Cores
* **Memory:** 4 GB

[Gitlab CE hardware requirements by number of users](http://docs.gitlab.com/ce/install/requirements.html#hardware-requirements)

## Dependencies

```bash
sudo apt update
sudo apt install -y ca-certificates curl openssh-server postgresql-contrib postfix
```

**Postfix Options**
1. Internet Server
2. <EMAIL_URL> (example.com)

## Install Gitlab CE

```bash
curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash
sudo apt install -y gitlab-ce
```

### Setup URL

```bash
sudo nano /etc/gitlab/gitlab.rb
```

**Change line**
```bash
external_url 'http://<GITLAB_URL>' #http://gitlab.example.com
```

```bash
sudo gitlab-ctl reconfigure
```

### Enable Firewall

```bash
sudo ufw allow http
```

### First Time Login

1. **In Browser:** `http://<GITLAB_URL>`

2. Follow the prompts on page to set administrator password.

3. Login with the following credentials:
    * **Username:** root
    * **Password:** <PASSWORD_SET_IN_PROMPT>

### Secure Registration

1. Click 'Admin area'
2. Click Gear icon
3. Click 'Settings'
    * Choose One:
        * Uncheck 'sign-up enabled'
        * Add domain to whitelisted domains

## Free SSL Encryption (Optional)

### Install letsencrypt Certbot

```bash
sudo apt install -y letsencrypt
```

### Generate Certs

```bash
sudo mkdir -p /var/www/letsencrypt
sudo nano /etc/gitlab/gitlab.rb
```

**Edit line**
```bash
nginx['custom_gitlab_server_config'] = "location ^~ /.well-known { root /var/www/letsencrypt; }"
```

```bash
sudo gitlab-ctl reconfigure
sudo letsencrypt certonly -a webroot -w /var/www/letsencrypt -d <GITLAB_URL>
```
**Provide valid email for notifications**

### Update Gitlab Config

```bash
sudo nano /etc/gitlab/gitlab.rb
```

**Edits lines**
```bash
external_url 'https://<GITLAB_URL>'
nginx['redirect_http_to_https'] = true
nginx['ssl_certificate'] = "/etc/letsencrypt/live/<GITLAB_URL>/fullchain.pem"
nginx['ssl_certificate_key'] = "/etc/letsencrypt/live/<GITLAB_URL>/privkey.pem"
```

```bash
sudo gitlab-ctl reconfigure
```

### Autorenew Certs

```bash
sudo crontab -e
```

**Add lines**
update the ssl certs on @ 2am the 15th of every other month
```bash
0 2 15 */2 * /usr/bin/letsencrypt renew >> /var/log/le-renew.log
5 2 15 */2 * /usr/bin/gitlab-ctl restart nginx
```

### Enable Firewall

```bash
sudo ufw allow https
```

## Enable Docker Container Registry (Optional)

### Generate SSL Certs

```bash
#registry.example.com
sudo letsencrypt certonly -a webroot -w /var/www/letsencrypt -d <REGISTRY_URL>
```

### Update Gitlab Config

```bash
sudo nano /etc/gitlab/gitlab.rb
```

**Edits lines**
```bash
registry_external_url 'https://<REGISTRY_URL>'
registry_nginx['ssl_certificate'] = "/etc/letsencrypt/live/<REGISTRY_URL>/fullchain.pem"
registry_nginx['ssl_certificate_key'] = "/etc/letsencrypt/live/<REGISTRY_URL>/privkey.pem"
```

```bash
sudo gitlab-ctl reconfigure
```