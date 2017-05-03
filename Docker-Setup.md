#Docker Setup

## Remove Legacy Docker

```bash
sudo apt remove --purge -y docker docker-engine
```

## Install Prerequisites

```bash
sudo apt update
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
```
## Install Docker Community Edition

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt update
sudo apt install -y docker-ce docker-compose
```

## Add user to docker group

```bash
sudo usermod -aG docker $USER
```