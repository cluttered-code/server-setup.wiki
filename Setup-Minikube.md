# Setup Minikube

[Official Guide](https://kubernetes.io/docs/getting-started-guides/minikube/)

## Prerequisites

### Install Virtual Box

```bash
sudo apt remove virtualbox*
sudo add-apt-repository "deb http://download.virtualbox.org/virtualbox/debian $(lsb_release -cs) contrib"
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
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/
```

## Start minikube

```bash
minikube start
```

## Enable Docker in Minikube
```bash
eval $(minikube docker-env)
```

## Setup Private Registry

```bash
kubectl create secret docker-registry gitlab-registry --docker-server=registry.cluttered-code.com --docker-username=root --docker-password=<PASSWORD> --docker-email=noreply@gitlab.cluttered-code.com
```

## Add Heapster Addon

```bash
minikube addons enable heapster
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