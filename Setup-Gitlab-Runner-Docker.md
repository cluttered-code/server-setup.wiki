# Setup Gitlab Runner (Docker)

## Install Docker

[Setup Docker](Docker-Setup)

## Create Configuration Directory

```bash
sudo mkdir -p /srv/gitlab-runner/config
```

## Run Gitlab-Runner in Docker

```bash
docker run -d --name gitlab-runner --restart always \
  -v /srv/gitlab-runner/config:/etc/gitlab-runner \
  -v /var/run/docker.sock:/var/run/docker.sock \
  gitlab/gitlab-runner:alpine
```

## Register Runner

```bash
docker exec -it gitlab-runner gitlab-runner register
```
**Follow Prompts**

## Obtain Registration Token

1. Login to the Gitlab repository
2. Click: 'Admin area'
3. Click: 'Runners'

## Register Gitlab-Runner

```bash
docker exec -it gitlab-runner gitlab-runner register
```

## Change Configuration

```bash
sudo nano /srv/gitlab-runner/config/config.toml
```

**Edit lines**
```bash
privileged = true
volumes = ["/cache", "/var/run/docker.sock:/var/run/docker.sock"]
```

**Set Concurrency (Optional)**
```bash
concurrent = 2
```

## Cleanup All Exited Containers

```bash
docker ps -a | grep Exit | cut -d ' ' -f 1 | xargs docker rm
```