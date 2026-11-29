---
title: "External Secrets Operator Helm Chart 2.14.0 Upgrade"
description: "External Secrets Operator Helm chart 2.14.0 ships ESO v2.14.0: what changed since 2.13.0, helm upgrade commands with --version 2.14.0, CRDs and checks."
publishDate: "2026-10-24"
author: "Luca Berton"
category: "security"
difficulty: "intermediate"
timeToComplete: "15 minutes"
updatedDate: "2026-11-29"
relatedRecipes:
  - "what-s-new-in-external-secrets-operator-helm-chart-2-15-0"
  - "external-secrets-operator"
  - "what-s-new-in-external-secrets-operator-helm-chart-2-13-0"
kubernetesVersion: "1.27+"
tags:
  - "external-secrets"
  - "helm"
  - "secrets-management"
  - "security"
  - "upgrade"
  - "operators"
---
> 💡 **Quick Answer:** Helm chart `2.14.0` of External Secrets Operator installs ESO `v2.14.0` (the chart version and the app version are the same number). The `helm-chart-2.14.0` GitHub release has no changelog; the changes are listed in the `v2.14.0` release. Upgrade with `helm upgrade external-secrets external-secrets/external-secrets -n external-secrets --version 2.14.0`.

## The Problem

A new chart version (`helm-chart-2.14.0`) was published for External Secrets Operator (ESO), but the release notes field on GitHub is effectively empty — it just repeats "External secrets management for Kubernetes" instead of listing actual changes, fixes, or breaking changes.

A newer chart has been published since: see [External Secrets Operator Helm chart 2.15.0](/recipes/security/what-s-new-in-external-secrets-operator-helm-chart-2-15-0/).

## The Solution

Since the shipped release notes don't give operators anything concrete to act on, don't guess at features. Instead:

1. Treat this as a routine chart/version bump until proven otherwise.
2. Diff the chart and CRDs between `2.13.0` and `2.14.0` before rolling out to production.
3. Follow the standard ESO upgrade checklist (CRDs, webhook certs, controller version) since ESO upgrades can touch CRDs that require `--force` or manual `kubectl apply` in some chart versions.

## What's New

The `helm-chart-2.14.0` release page carries no changelog. The chart packages ESO `v2.14.0`, and that release lists the changes since `v2.13.0`. The ones an operator is most likely to notice:

- **feat:** the `GithubAccessToken` generator can read the GitHub App ID and installation ID from Secrets (#7038)
- **fix(vault):** the mount prefix is stripped when the metadata path is built, as it already was for the data path (#6999)
- **fix(clusterexternalsecret):** the namespace finalizer of a `ClusterExternalSecret` is now safe for long names (#7040)
- **fix(security):** controller status and event errors are sanitized (#7149)
- **fix:** 1Password SDK errors are kept generic (#7130)
- Go toolchain and dependency bumps

The release notes list no breaking change. Read the full list before you upgrade:

- https://github.com/external-secrets/external-secrets/releases/tag/v2.14.0
- https://github.com/external-secrets/external-secrets/releases/tag/helm-chart-2.14.0

To see what changed in the chart templates and default values:

```bash
git clone https://github.com/external-secrets/external-secrets.git
cd external-secrets
git diff helm-chart-2.13.0 helm-chart-2.14.0 -- deploy/charts/external-secrets
```

## Upgrade Steps

Standard Helm-based upgrade for ESO. Always upgrade CRDs explicitly, since ESO ships CRDs outside the normal Helm hook lifecycle in some versions.

```bash
# Add/update the repo
helm repo add external-secrets https://charts.external-secrets.io
helm repo update

# Check what version you currently have
helm list -n external-secrets

# Inspect the default values diff before upgrading (optional but recommended)
helm show values external-secrets/external-secrets --version 2.14.0 > new-values.yaml
helm get values external-secrets -n external-secrets > current-values.yaml
diff current-values.yaml new-values.yaml

# Upgrade CRDs first (ESO recommends this for chart-based installs)
kubectl apply -f https://raw.githubusercontent.com/external-secrets/external-secrets/helm-chart-2.14.0/deploy/crds/bundle.yaml

# Upgrade the release
helm upgrade external-secrets external-secrets/external-secrets \
  --namespace external-secrets \
  --version 2.14.0 \
  --reuse-values
```

Note: the Git tag `helm-chart-2.14.0` is chart version `2.14.0` in the Helm repository (app version `v2.14.0`). Do not pass `0.14.0`: that is an old chart from the 0.x line and would downgrade the operator. Confirm the versions the repository offers before setting `--version`:

```bash
helm search repo external-secrets/external-secrets --versions | head -5
```

## Verify

```bash
# Confirm the deployed chart and app version
helm list -n external-secrets

# Confirm controller pods are healthy on the new image
kubectl get pods -n external-secrets -l app.kubernetes.io/name=external-secrets

# Confirm CRDs are present and healthy
kubectl get crds | grep external-secrets.io

# Confirm existing ExternalSecret resources still sync
kubectl get externalsecrets -A
kubectl describe externalsecret <name> -n <namespace>
```

Look for `SecretSynced` status conditions remaining `True` after the upgrade — a flip to `False` indicates a provider API or RBAC regression introduced by the new chart/controller version.

## Common Issues

- **CRD validation errors on upgrade**: Helm doesn't always update existing CRDs on `helm upgrade`. Apply the CRD bundle manually (as shown above) before upgrading the release.
- **Webhook TLS cert mismatch**: if the `certController` was previously disabled and is now enabled (or vice versa) between chart versions, the validating/mutating webhook can start rejecting ExternalSecret/SecretStore objects — check `kubectl get validatingwebhookconfigurations | grep external-secrets`.
- **Empty/thin release notes**: when upstream publishes a release with no real changelog, don't roll it into production without first diffing the chart templates and `values.yaml` yourself, as shown in the diff command above.

## Best Practices

- Pin the exact chart version in your GitOps manifests (Argo CD `Application` / Flux `HelmRelease`) rather than tracking `latest`.
- Always upgrade CRDs before the Helm release when using ESO's chart, since CRD schema changes are a common source of silent sync failures.
- Run the upgrade in a staging namespace/cluster first and confirm `ExternalSecret` sync status before touching production secret stores.
- Subscribe to the ESO GitHub Releases feed rather than relying on in-dashboard release text, since (as seen here) the notes field is sometimes left empty for chart-only bumps.
