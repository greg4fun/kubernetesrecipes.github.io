---
title: "What's New in Tekton Pipelines v1.19.0"
description: "Tekton Pipelines v1.19.0: OTLP endpoint path change, Matrix include naming, and upgrade steps for operators."
publishDate: "2026-12-01"
author: "Luca Berton"
category: "deployments"
difficulty: "intermediate"
timeToComplete: "15 minutes"
kubernetesVersion: "1.28+"
tags:
  - "tekton"
  - "ci-cd"
  - "pipelines"
  - "otlp"
  - "observability"
  - "upgrade"
---
> 💡 **Quick Answer:** Tekton Pipelines v1.19.0 changes how pathless OTLP HTTP endpoints resolve in `config-observability` (now targeting `/` instead of the collector's standard routes), and adds DNS-label-based naming for `Matrix` include-only child TaskRuns/PipelineRuns. Apply the release manifest with `kubectl apply` and verify the OTLP endpoint config before upgrading if you export metrics/traces.

## The Problem

Operators running Tekton Pipelines on v1.18.0 need to know whether upgrading to v1.19.0 breaks existing observability exporters or CI pipeline configs, and what the safe upgrade path is.

## The Solution

Upgrade to v1.19.0 using the official release manifest, review the one breaking change around OTLP HTTP pathless endpoints, and optionally verify the release artifacts via Sigstore/Rekor attestation before rolling out to production clusters.

## Whats New

**Upgrade Notice (breaking behavior change):**

- 🚨 **OTLP HTTP endpoints (#10825):** If `config-observability` uses `http/protobuf` and `metrics-endpoint` / `tracing-endpoint` are configured *without* a path, Tekton now sends requests to `/` instead of the collector's standard OTLP routes, following upstream OpenTelemetry endpoint behavior. If your collector expects the default `/v1/metrics` or `/v1/traces` paths, you must explicitly append them to the configured URL.

**Features:**

- ✨ **Matrix include naming (#10297):** When a `Matrix` is include-only and every `include[]` entry has a unique, valid DNS-label `name`, child TaskRuns/PipelineRuns are now named `<pipelineRunName>-<pipelineTaskName>-<includeName>` instead of a numeric index. Falls back to numeric indexing otherwise — backward compatible.

**Fixes:**

- 🐛 Submit all remote references before requeue (#10643)
- 🐛 Fix missing result import in status_test.go (#11051)
- 🐛 Use merge checkout for image performance (#11047)
- 🐛 Reduce runtime helper dependencies (#11005)
- 🐛 Align conformance and docs with status description stripping (#10790)

**Misc / internal:**

- 🔨 Isolate SPIRE entrypoint runtime dependencies (#11011) — reduces entrypoint binary size, memory usage, and startup time by separating SPIRE workload identity and result signing from controller dependencies.
- 🔨 Upgrade `go-jose/go-jose` v3 → v4 (#10972)
- 🔨 Bump OTel SDK with `knative.dev/pkg` semconv alignment (#10825)
- 🔨 Separate sidecar emission from controller log reading (#11009)
- 🔨 Large batch of Go module / GitHub Actions / `/tekton` dependency bumps

Docs/Examples for this release: [docs](https://github.com/tektoncd/pipeline/tree/v1.19.0/docs), [examples](https://github.com/tektoncd/pipeline/tree/v1.19.0/examples).

## Upgrade Steps

1. Back up current `config-observability` ConfigMap and any custom Tekton configuration.

```bash
kubectl get configmap config-observability -n tekton-pipelines -o yaml > config-observability-backup.yaml
```

2. If `metrics-endpoint` or `tracing-endpoint` are set without a path and you rely on standard OTLP routes, update them explicitly before or immediately after upgrade:

```bash
kubectl edit configmap config-observability -n tekton-pipelines
# e.g. change:
#   metrics-endpoint: http://otel-collector:4318
# to:
#   metrics-endpoint: http://otel-collector:4318/v1/metrics
# and:
#   tracing-endpoint: http://otel-collector:4318/v1/traces
```

3. Apply the v1.19.0 release manifest:

```bash
kubectl apply -f https://infra.tekton.dev/tekton-releases/pipeline/previous/v1.19.0/release.yaml
```

4. (Optional, recommended for production) Verify the release artifacts' provenance via Rekor before/after applying:

```bash
REKOR_UUID=108e9186e8c5677a4bc94b057c6b11db44e9f9a2e3781c053ccf47bd906fb066fe757804c61909be
rekor-cli get --uuid $REKOR_UUID --format json | jq -r .Attestation | jq .
```

```bash
RELEASE_FILE=https://infra.tekton.dev/tekton-releases/pipeline/previous/v1.19.0/release.yaml
REKOR_ATTESTATION_IMAGES=$(rekor-cli get --uuid "$REKOR_UUID" --format json | jq -r .Attestation | jq -r '.subject[]|.name + ":v1.19.0@sha256:" + .digest.sha256')
curl -L "$RELEASE_FILE" > release.yaml
for image in $REKOR_ATTESTATION_IMAGES; do
  printf $image; grep -q $image release.yaml && echo " ===> ok" || echo " ===> no match";
done
```

## Verify

Check controller/webhook pods are running the new version:

```bash
kubectl get pods -n tekton-pipelines
kubectl get deployment tekton-pipelines-controller -n tekton-pipelines -o jsonpath='{.spec.template.spec.containers[0].image}'
```

Confirm the CRD/version reports v1.19.0:

```bash
kubectl get configmap pipelines-info -n tekton-pipelines -o jsonpath='{.data.version}'
```

Run a Matrix include-only PipelineRun and confirm child TaskRun names use the DNS-label `include[].name` suffix instead of numeric indices:

```bash
kubectl get taskruns -l tekton.dev/pipelineRun=<your-pipelinerun-name>
```

If using OTLP export, confirm metrics/traces still arrive at the collector after the endpoint path update.

## Common Issues

- **Metrics/traces stop arriving after upgrade:** caused by the OTLP pathless-endpoint behavior change (#10825). Add `/v1/metrics` and `/v1/traces` explicitly to `metrics-endpoint`/`tracing-endpoint` in `config-observability`.
- **Matrix child run names unexpectedly still numeric:** one or more `include[].name` values are not unique or not valid DNS labels; fix naming to opt into the new scheme.
- **Image pull/verification mismatch:** re-run the Rekor attestation comparison script against the exact `release.yaml` you applied; a mismatch usually means a cached or mirrored manifest.

## Best Practices

- Audit `config-observability` for pathless OTLP endpoint URLs before upgrading any Tekton installation that exports telemetry.
- Adopt unique, valid DNS-label `include[].name` values in Matrix-based pipelines going forward for more readable TaskRun/PipelineRun names.
- Use the Rekor/Sigstore attestation verification steps in CI before promoting the release manifest to production clusters.
- Pin the exact release manifest URL (tagged `v1.19.0`, not `latest`) in GitOps configs for reproducible installs.
