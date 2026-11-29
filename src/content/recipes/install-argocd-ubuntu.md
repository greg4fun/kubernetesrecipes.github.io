---
title: "How to Install ArgoCD on Ubuntu: Server and CLI"
description: "How to install ArgoCD on a Kubernetes cluster on Ubuntu: apply the install manifest, install the argocd CLI, log in as admin and create a first Application."
category: "deployments"
difficulty: "beginner"
publishDate: "2026-04-02"
updatedDate: "2026-11-29"
tags: ["argocd", "gitops", "installation", "ubuntu", "continuous-delivery"]
author: "Luca Berton"
relatedRecipes:
  - "kubernetes-readiness-probe-guide"
  - "install-kubernetes-ubuntu"
  - "what-s-new-in-argo-cd-v3-6-0-upgrade-guide-for-operators"
  - "install-helm-ubuntu"
  - "argocd-sync-waves-ordering"
---

> 💡 **Quick Answer:** Argo CD runs inside the cluster, so the server install is the same on every Ubuntu release: `kubectl create namespace argocd`, then `kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml`. On the Ubuntu host you only install the `argocd` CLI: download `argocd-linux-amd64` from the GitHub release and `sudo install -m 555` it into `/usr/local/bin`. Read the first admin password with `argocd admin initial-password -n argocd`.

## The Problem

You have a Kubernetes cluster on Ubuntu and need GitOps-based continuous delivery. ArgoCD watches your Git repository and automatically syncs changes to your cluster.

## The Solution

### Prerequisites

- Running Kubernetes cluster (see [Install Kubernetes on Ubuntu](/recipes/deployments/install-kubernetes-ubuntu/))
- kubectl configured and working
- Helm installed (see [Install Helm on Ubuntu](/recipes/helm/install-helm-ubuntu/))

### Install ArgoCD on Ubuntu

```bash
# Install ArgoCD (server-side apply: some Argo CD CRDs are too large for client-side apply)
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for pods
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=argocd-server -n argocd --timeout=300s
```

### Install the argocd CLI on Ubuntu

The CLI is one static binary. There is no apt package from the Argo CD project; download the binary from the GitHub release (use `argocd-linux-arm64` on ARM machines):

```bash
# Latest release
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64

# Or the version that the "stable" manifest installs, so CLI and server match
VERSION=$(curl -L -s https://raw.githubusercontent.com/argoproj/argo-cd/stable/VERSION)
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/download/v$VERSION/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64

argocd version --client
```

### Log In and Create the First Application

```bash
# Get initial admin password
argocd admin initial-password -n argocd
# Same value, without the CLI:
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
echo

# Port-forward to access UI
kubectl port-forward svc/argocd-server -n argocd 8080:443 &

# Login
argocd login localhost:8080 --username admin --password $(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d) --insecure

# Register your first application
argocd app create my-app \
  --repo https://github.com/myorg/my-app.git \
  --path k8s \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default \
  --sync-policy automated \
  --auto-prune \
  --self-heal

# Or declaratively
cat << 'EOF' | kubectl apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/my-app.git
    targetRevision: HEAD
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
EOF

# Verify
argocd app list
argocd app get my-app
```

### Expose ArgoCD with Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-server
  namespace: argocd
  annotations:
    nginx.ingress.kubernetes.io/ssl-passthrough: "true"
    nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
spec:
  ingressClassName: nginx
  rules:
    - host: argocd.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: argocd-server
                port:
                  number: 443
  tls:
    - hosts:
        - argocd.example.com
      secretName: argocd-tls
```

```mermaid
graph LR
    A[Git Repository] -->|Watch| B[ArgoCD]
    B -->|Compare| C{Desired vs Live state}
    C -->|Out of sync| D[Auto-sync to cluster]
    C -->|In sync| E[Healthy]
    D --> F[Kubernetes Cluster]
    B -->|Self-heal| F
```

## Common Issues

- **Can't get initial password** — secret `argocd-initial-admin-secret` is auto-deleted after first login in newer versions
- **Timeout connecting to ArgoCD** — ensure port-forward is running or ingress is configured
- **Sync failed** — check Application events: `argocd app get <name>`
- **Out of sync but won't auto-sync** — enable `automated` in syncPolicy

## Best Practices

- **Change the default admin password** immediately after first login
- **Use SSO/OIDC** instead of local accounts for production
- **Create ArgoCD Projects** to restrict which repos and clusters each team can use
- **Enable auto-prune and self-heal** for true GitOps

## Key Takeaways

- ArgoCD is the standard GitOps tool for Kubernetes
- It watches Git and automatically reconciles cluster state
- Install is a single kubectl apply — no Helm chart required
- Always secure the admin account and enable RBAC
