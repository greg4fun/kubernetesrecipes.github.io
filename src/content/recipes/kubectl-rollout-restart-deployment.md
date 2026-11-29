---
title: "kubectl rollout restart: Deployment, StatefulSet, DaemonSet"
description: "kubectl rollout restart deployment/NAME: restart one Deployment, every Deployment in a namespace, StatefulSets and DaemonSets, watch the rollout and undo it."
category: "deployments"
publishDate: "2026-04-20"
updatedDate: "2026-11-29"
author: "Luca Berton"
difficulty: "beginner"
timeToComplete: "5 minutes"
kubernetesVersion: "1.15+"
tags: ["kubectl", "rollout", "restart", "deployment", "rolling-update"]
relatedRecipes:
  - "kubernetes-readiness-liveness-startup"
  - "kubernetes-graceful-shutdown-guide"
  - "kubernetes-rolling-update-strategy"
  - "deployment-strategies"
---

> 💡 **Quick Answer:** `kubectl rollout restart deployment/myapp` triggers a rolling restart by adding a `kubectl.kubernetes.io/restartedAt` annotation to the pod template. Pods are replaced using the Deployment's `maxSurge`/`maxUnavailable` strategy, so there is no downtime when the Deployment has more than one replica and a readiness probe. There is no `kubectl restart` command: `rollout restart` is the way to restart a Deployment, StatefulSet or DaemonSet.

## The Problem

You need to restart all pods in a Deployment without:
- Changing the pod spec or image tag
- Causing downtime
- Manually deleting pods one by one
- Losing track of rollout history

Common reasons: pick up ConfigMap/Secret changes (without Reloader), clear in-memory caches, restart after a dependency recovery.

## The Solution

```bash
# Restart a Deployment
kubectl rollout restart deployment/myapp

# Restart a StatefulSet
kubectl rollout restart statefulset/redis

# Restart a DaemonSet
kubectl rollout restart daemonset/fluentd

# Restart in a specific namespace
kubectl rollout restart deployment/myapp -n production
```

### What Happens Under the Hood

```mermaid
sequenceDiagram
    participant User as kubectl
    participant API as API Server
    participant RC as Deployment Controller
    participant RS as ReplicaSet
    
    User->>API: PATCH deployment (add restartedAt annotation)
    API->>RC: Deployment spec changed
    RC->>RS: Create new ReplicaSet
    RS->>RS: Scale up new pods (maxSurge)
    RS->>RS: Scale down old pods (maxUnavailable)
    RC-->>User: Rollout complete
```

### Watch the Rollout

```bash
# Watch rollout progress
kubectl rollout status deployment/myapp
# Waiting for deployment "myapp" rollout to finish: 1 out of 3 new replicas have been updated...
# Waiting for deployment "myapp" rollout to finish: 2 out of 3 new replicas have been updated...
# deployment "myapp" successfully rolled out

# Check rollout history
kubectl rollout history deployment/myapp
# REVISION  CHANGE-CAUSE
# 1         <none>
# 2         <none>  (restart)

# Verify the annotation
kubectl get deployment myapp -o jsonpath='{.spec.template.metadata.annotations.kubectl\.kubernetes\.io/restartedAt}'
# 2026-04-20T15:30:00Z
```

### kubectl restart deployment or pod: the Options

`kubectl restart` does not exist. Pick one of these:

```bash
# Rolling restart of a workload (recommended)
kubectl rollout restart deployment/myapp

# Restart one pod: delete it, its controller creates a replacement
kubectl delete pod myapp-7d4b9c6f5-x2x8k

# Stop everything, then start again (causes downtime)
kubectl scale deployment/myapp --replicas=0
kubectl scale deployment/myapp --replicas=3
```

A pod that no controller owns (created with `kubectl run`) is not recreated after `kubectl delete pod`.

### Restart All Deployments in a Namespace

```bash
# Restart all deployments
kubectl rollout restart deployment -n production

# Restart matching a label
kubectl get deployments -l app.kubernetes.io/part-of=mystack -o name | \
  xargs -I{} kubectl rollout restart {}
```

### Rollback If Something Goes Wrong

```bash
# Undo the restart (rollback to previous revision)
kubectl rollout undo deployment/myapp

# Rollback to specific revision
kubectl rollout undo deployment/myapp --to-revision=1

# Pause a bad rollout
kubectl rollout pause deployment/myapp

# Resume after fixing
kubectl rollout resume deployment/myapp
```

### Control Restart Speed

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2        # Create 2 extra pods during restart
      maxUnavailable: 1  # Only 1 pod down at a time
  template:
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: app
          image: myapp:1.0.0
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 5
```

## Common Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| Rollout stuck | New pods failing readiness | Check pod logs, fix probe |
| All pods restarted at once | `maxUnavailable: 100%` | Set conservative strategy |
| ConfigMap change not visible in running pods | Env vars and `subPath` mounts are never updated live | Run `kubectl rollout restart`: the new pods read the new ConfigMap |
| Restart too slow | Low maxSurge | Increase maxSurge for faster rollout |
| "error: rollout restart is not supported" | Wrong resource type | Only Deployment, StatefulSet, DaemonSet supported |

## Best Practices

1. **Always have readiness probes** — rollout waits for probe success before continuing
2. **Use `terminationGracePeriodSeconds`** — gives pods time to drain connections
3. **Watch with `rollout status`** — catch failures early
4. **Consider Reloader instead** — auto-restarts on ConfigMap/Secret change
5. **Don't restart StatefulSets carelessly** — ordered restart may cause quorum loss

## Key Takeaways

- `kubectl rollout restart` uses the workload's rolling update strategy — no downtime with 2+ replicas and a readiness probe
- Works on Deployments, StatefulSets, and DaemonSets
- Adds `restartedAt` annotation — doesn't change your image or config
- Use `rollout undo` to immediately rollback if something breaks
- Available since Kubernetes 1.15 — no additional tools needed
