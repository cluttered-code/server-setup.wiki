# Setup Minikube

[Official Guide](https://kubernetes.io/docs/getting-started-guides/minikube/)

## Prerequisites

### Install Virtual Box

```bash
sudo apt remove virtualbox*
sudo sh -c 'echo "deb http://download.virtualbox.org/virtualbox/debian xenial contrib" >> /etc/apt/sources.list.d/virtualbox.list'
wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -
sudo apt update
sudo apt install -y virtualbox-5.1
```

### Install kubectl

```bash
curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl && chmod +x kubectl && sudo mv kubectl /usr/local/bin/
```

### Enable Autocompletion

```bash
echo "\nsource <(kubectl completion bash)" >> ~/.bashrc
source ~/.bashrc
```

## Install minikube

```bash
curl -Lo minikube https://storage.googleapis.com/minikube/releases/v0.18.0/minikube-linux-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/
```

## Start minikube

```bash
minikube start
```

## Setup Private Registry

```bash
kubectl create secret docker-registry gitlab-registry --docker-server=registry.cluttered-code.com --docker-username=root --docker-password=<PASSWORD> --docker-email=noreply@gitlab.cluttered-code.com
```

## Add Heapster Addon

```bash
minikube addons enable heapster
```

### View Heapster

```bash
minikube addons open heapster
```

## Stop minikube

```bash
minikube stop
```

## Delete minikube VM

```bash
minikube delete
```

## View Dashboard

```bash
minikube dashboard
```

## kubectl Context

```bash
kubectl config use-context minikube
```