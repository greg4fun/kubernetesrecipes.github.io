---
title: "Install Kubernetes on Debian: Setup Guide"
description: "Step-by-step guide to install Kubernetes on Debian with kubeadm. Covers containerd, kubeadm init, CNI setup, and worker node joining for Debian 11/12."
category: "deployments"
difficulty: "beginner"
publishDate: "2026-04-02"
tags: ["kubernetes", "installation", "debian", "kubeadm", "containerd"]
author: "Luca Berton"
relatedRecipes:
  - "install-helm-debian"
  - "install-argocd-debian"
  - "kubernetes-debugging-toolkit"
---

> 💡 **Quick Answer:** Step-by-step guide to install Kubernetes on Debian with kubeadm. Covers containerd, kubeadm init, CNI setup, and worker node joining for Debian 12/13.

## The Problem

You need to install a production-ready Kubernetes cluster on Debian (Debian 12/13). This guide covers the complete process from prerequisites to a running cluster.

## The Solution

### Prerequisites

- 2+ CPUs per node
- 2GB+ RAM per node
- Unique hostname, MAC address, and product UUID on each node
- Full network connectivity between nodes
- Swap disabled

### Install Kubernetes on Debian

```bash
# Disable swap (required for Kubernetes)
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab

# Load kernel modules
cat << EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

# Sysctl params
cat << EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system

# Install containerd 2.x (containerd.io from Docker's repository; Debian's own
# containerd package is 1.x, and Kubernetes 1.35 was the last release to support 1.x)
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt-get update
sudo apt-get install -y containerd.io
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd

# Add Kubernetes apt repository
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

# Install kubeadm, kubelet, kubectl
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable kubelet

# Initialize cluster (control plane node only)
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

# Configure kubectl
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Install Calico CNI (manifest method; Calico recommends its Tigera operator for new clusters)
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/calico.yaml

# Verify
kubectl get nodes
kubectl get pods -A
```

### Join Worker Nodes

On the control plane, generate the join command:

```bash
kubeadm token create --print-join-command
```

On each worker node, run the prerequisites above (containerd + kubeadm/kubelet), then:

```bash
# Paste the join command from above
sudo kubeadm join <control-plane-ip>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

### Verify the Cluster

```bash
kubectl get nodes -o wide
# NAME          STATUS   ROLES           AGE   VERSION
# control-01    Ready    control-plane   5m    v1.37.3
# worker-01     Ready    <none>          2m    v1.37.3
# worker-02     Ready    <none>          2m    v1.37.3

kubectl get pods -A
```

```mermaid
graph TD
    A[Prepare nodes] --> B[Install containerd]
    B --> C[Install kubeadm/kubelet/kubectl]
    C --> D[kubeadm init on control plane]
    D --> E[Install CNI - Calico]
    E --> F[kubeadm join on workers]
    F --> G[Cluster ready]
```

## Common Issues

- **Swap not disabled** — kubeadm only warns, but the kubelet fails to start with swap on (`failSwapOn: true` by default), so `kubeadm init` times out waiting for it
- **Containerd not using systemd cgroup** — causes kubelet crashes
- **Firewall blocking ports** — control plane needs 6443, 2379-2380, 10250, 10257, 10259
- **Wrong CNI CIDR** — must match `--pod-network-cidr` in [kubeadm init](/recipes/configuration/kubernetes-kubeadm-init-guide/)

## Best Practices

- **Pin package versions** — prevent accidental upgrades breaking your cluster
- **Use systemd cgroup driver** — matches kubelet's default on modern systems
- **Configure HA control plane** — 3+ control plane nodes for production
- **Back up etcd** — before any upgrade or change

## Key Takeaways

- kubeadm is the standard tool for bootstrapping Kubernetes clusters
- containerd with systemd cgroup is the recommended runtime
- Always install a CNI plugin after kubeadm init
- Pin kubelet, kubeadm, kubectl versions to prevent drift
