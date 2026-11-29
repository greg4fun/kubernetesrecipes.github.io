---
title: "External Secrets Operator Helm Chart 2.15.0: What's New"
description: "External Secrets Operator Helm chart 2.15.0 ships ESO v2.15.0: fixes and features since 2.14.0, helm upgrade with --version 2.15.0, CRDs and sync checks."
publishDate: "2026-11-11"
author: "Luca Berton"
category: "security"
difficulty: "intermediate"
timeToComplete: "15 minutes"
updatedDate: "2026-11-29"
relatedRecipes:
  - "external-secrets-operator"
  - "external-secrets-operator-helm-chart-2-14-0-what-s-new-and-upgrade-guide"
kubernetesVersion: "1.27+"
tags:
  - "external-secrets"
  - "secrets-management"
  - "helm"
  - "security"
  - "upgrade"
  - "gitops"
---
> 💡 **Quick Answer:** Helm chart `2.15.0` of External Secrets Operator (ESO) installs ESO `v2.15.0`. The `helm-chart-2.15.0` GitHub release has no changelog; the changes are listed in the `v2.15.0` release (bug fixes for PushSecret, Azure Key Vault and the webhook provider, plus an option to disable ClusterSecretStores for PushSecrets). Upgrade with `helm upgrade external-secrets external-secrets/external-secrets -n external-secrets --version 2.15.0`, then check that every `ExternalSecret` still syncs.

## The Problem

A new chart version of External Secrets Operator (`helm-chart-2.15.0`, up from `helm-chart-2.14.0`) has been published, but the release page (https://github.com/external-secrets/external-secrets/releases/tag/helm-chart-2.15.0) does not include a populated changelog — it only repeats the project tagline ("External secrets management for Kubernetes"). Operators still need a safe path to decide whether to upgrade and how to validate the cluster afterward.

## The Solution

Since no specific breaking changes, deprecations, or new flags are documented in this release's notes, apply the standard ESO upgrade procedure: back up current `ExternalSecret`/`SecretStore` resources, update CRDs, upgrade the Helm release, and confirm secrets continue to sync. Always cross-check the linked release page yourself before upgrading production, since notes can be populated after initial tagging.

New to ESO? Start with the [External Secrets Operator install guide](/recipes/security/external-secrets-operator/), which covers the first Helm install and the provider setup.

## What's New

The `helm-chart-2.15.0` release page carries no changelog. The chart packages ESO `v2.15.0`, and that release lists the changes since `v2.14.0`. The ones an operator is most likely to notice:

- **feat:** an option to disable `ClusterSecretStores` for PushSecrets (#7217)
- **feat:** resources are requeued when controller classes are updated (#7211)
- **feat:** templating bounds are logged and the size of some templating functions is restricted (#7212)
- **fix:** soft-deleted Azure Key Vault secrets are recovered (#6692)
- **fix:** remote keys that are still in use are no longer deleted (#7165)
- **fix(security):** the webhook provider limits the response size (#7172)
- **fix(providers):** the HTTP proxy is preserved when a custom TLS transport is applied (#6725)
- **fix:** the Kubernetes provider returns `NoSecretError` when the source secret is missing (#7223)
- **fix:** the namespace check when `ClusterSecretStore` is disabled (#7206)

The release notes list no breaking change. Read the full list before you upgrade:

- https://github.com/external-secrets/external-secrets/releases/tag/v2.15.0
- https://github.com/external-secrets/external-secrets/releases/tag/helm-chart-2.15.0
- Chart diff: `https://github.com/external-secrets/external-secrets/compare/helm-chart-2.14.0...helm-chart-2.15.0`

## Upgrade Steps

```bash
# Add/update the Helm repo
helm repo add external-secrets https://charts.external-secrets.io
helm repo update

# Check current installed version
helm list -n external-secrets

# Back up existing resources (recommended before any upgrade)
kubectl get externalsecrets,secretstores,clustersecretstores -A -o yaml > eso-backup-$(date +%F).yaml

# Dry-run the upgrade to review diffs
helm upgrade external-secrets external-secrets/external-secrets \
  -n external-secrets \
  --version 2.15.0 \
  --dry-run

# Apply the upgrade (chart manages CRDs by default)
helm upgrade external-secrets external-secrets/external-secrets \
  -n external-secrets \
  --version 2.15.0 \
  --install \
  --wait
```

If you installed CRDs separately (not via the chart's `installCRDs`), update them explicitly:

```bash
kubectl apply -f https://raw.githubusercontent.com/external-secrets/external-secrets/helm-chart-2.15.0/deploy/crds/bundle.yaml
```

## Verify

```bash
# Confirm chart version and pod rollout
helm list -n external-secrets
kubectl get pods -n external-secrets -l app.kubernetes.io/name=external-secrets

# Confirm the controller is healthy
kubectl logs -n external-secrets deploy/external-secrets -c external-secrets --tail=50

# Confirm ExternalSecrets still sync (status should show SecretSynced=True)
kubectl get externalsecrets -A
kubectl describe externalsecret <name> -n <namespace>
```

## Common Issues

- **CRD drift**: if CRDs were installed outside the chart, `helm upgrade` may silently skip CRD updates — apply the CRD bundle manually as shown above.
- **Webhook cert rotation**: if the validating/mutating webhook pods restart, allow a minute for cert-controller to reconcile before creating new `ExternalSecret` objects.
- **Stale SecretStore auth**: provider credentials (AWS, Vault, GCP, Azure) are unaffected by chart bumps, but confirm `SecretStore`/`ClusterSecretStore` status remains `Valid` after upgrade.
- **Thin release notes**: when GitHub release notes are sparse (as here), don't assume "no changes" — diff the git tags or check the chart's `Chart.yaml` `appVersion` to see if the underlying controller image also changed.

## Best Practices

- Pin the exact chart version (`--version 2.15.0`) in CI/GitOps manifests instead of tracking `latest`.
- Run `helm diff upgrade` (via the `helm-diff` plugin) before applying to production clusters.
- Store the pre-upgrade `ExternalSecret`/`SecretStore` backup as part of your change log/runbook.
- Subscribe to the repo's release feed or watch the compare URL for future versions where notes may be thin — don't rely solely on release-page prose for security-relevant components like ESO.
- Test the upgrade first in a non-production namespace or cluster, confirming at least one `ExternalSecret` round-trips successfully before rolling out broadly.
