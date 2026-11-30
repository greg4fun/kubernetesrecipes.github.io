---
title: "OpenShift 5.0: What's New and Update from 4.22"
description: "OpenShift 5.0 (GA Nov 3, 2026) runs Kubernetes 1.36 and installs RHCOS 10 by default. Release date, support dates, key changes and the update from 4.22."
publishDate: "2026-11-29"
author: "Luca Berton"
category: "deployments"
tags:
  - "openshift"
  - "openshift-5.0"
  - "upgrade"
  - "release-notes"
  - "kubernetes-1.36"
  - "rhcos"
difficulty: "intermediate"
timeToComplete: "20 minutes"
kubernetesVersion: "1.36"
relatedRecipes:
  - "openshift-support-lifecycle-version-matrix"
  - "openshift-4-21-new-features-guide"
  - "openshift-4-20-new-features-guide"
  - "crun-vs-runc-container-runtime"
  - "openshift-cluster-update-process-explained"
  - "openshift-machineconfig-mcp-guide"
---

> 💡 **Quick Answer:** OpenShift Container Platform 5.0 reached general availability on **November 3, 2026**. It follows 4.22 (there is no 4.23) and uses **Kubernetes 1.36** with CRI-O. New installations run **RHCOS 10** (RHEL 10.2 packages) by default; a cluster updated from 4.22 stays on RHCOS 9 until you move every node. runC is deprecated, so set crun as the container runtime before you change the node operating system.

## The Problem

OpenShift 5.0 is the first release with a new major version number since OpenShift 4. Platform teams need to know what really changes: the Kubernetes version, the support dates, the node operating system, and what must be true on a 4.22 cluster before the update.

## Release Overview

| Property | Value |
|----------|-------|
| **Version** | OpenShift Container Platform 5.0 |
| **GA date** | November 3, 2026 |
| **Kubernetes version** | 1.36 (CRI-O runtime) |
| **Previous version** | 4.22 (EUS) |
| **Node OS, new installs** | RHCOS 10 (RHEL 10.2 packages) |
| **Node OS, updated clusters** | RHCOS 9 until you move all nodes to RHCOS 10 |
| **Full Support ends** | November 30, 2027 |
| **Maintenance Support ends** | November 30, 2028 |
| **EUS** | No EUS phase published in Red Hat's life cycle data (checked Nov 29, 2026) |
| **Update channels** | `stable-5.0`, `fast-5.0`, `candidate-5.0` |

Dates come from Red Hat's product life cycle data; the Kubernetes and RHCOS facts come from the 5.0 release notes. Confirm both before you plan: [OpenShift Life Cycle Policy](https://access.redhat.com/support/policy/updates/openshift/) and the [OpenShift 5.0 release notes](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/html/release_notes). For every 4.x release, see the [OpenShift lifecycle and version matrix](/recipes/configuration/openshift-support-lifecycle-version-matrix/).

## What's New in OpenShift 5.0

### RHCOS 10 and the end of runC

- RHCOS uses RHEL 10.2 packages, and **new 5.0 installations use RHCOS 10 by default**.
- An updated cluster can stay on RHCOS 9. If you move to RHCOS 10, you must move **all** nodes: a mix of RHCOS 9 and RHCOS 10 nodes is not supported, and you cannot go back from RHCOS 10 to RHCOS 9.
- **runC is deprecated in 5.0.** A machine config pool that still sets runC degrades when you try to move it to RHCOS 10. crun has been the default for new installations since 4.18; see [crun vs runc](/recipes/configuration/crun-vs-runc-container-runtime/).
- RHCOS 10 needs hardware that RHEL 10 supports. The release notes name `x86-64-v2` CPUs as not compatible.
- The node boot loader is now updated automatically when a node gets a new operating system image (x86_64 and ARM).

### AI-assisted operations

- The **MCP server for Red Hat OpenShift** is generally available, with OVN-Kubernetes and CNI diagnostics toolsets.
- The web console can generate **AI-powered update risk and status assessments** for an update path or an update in progress.
- Cluster update assessments with OpenShift Lightspeed are a Technology Preview.

### Networking

- Gateway API CRDs are updated to version 1.5.1.
- HAProxy is updated to 3.2.22, and an Ingress Controller can select its HAProxy version.
- Dual-stack (IPv4 and IPv6) networking on AWS is generally available.

### Nodes, registries and storage

- Dynamic Resource Allocation (DRA) improvements.
- Project-scoped [image pull secrets](/recipes/configuration/image-pull-secrets/) for mirrored registries are generally available.
- Container image signature verification with sigstore.
- CSI volume group snapshots are generally available; changed block tracking is a Technology Preview.
- oc-mirror plugin v1 is gone from the documentation; mirror with oc-mirror plugin v2.

### Security

- Quantum-safe key exchange with ML-KEM is available through the TLS security profiles.
- KMS v2 encryption for etcd (Technology Preview) now runs KMS plugins as sidecars next to the API server.

This list is a selection. Read the release notes for your platform (bare metal, vSphere, AWS, IBM Power, IBM Z) before the update.

## Update from 4.22 to 5.0

OpenShift minor updates must be contiguous, and 5.0 is the release after 4.22. A cluster on 4.20 or 4.21 has to reach 4.22 first.

```bash
# 1. Where is the cluster now?
oc get clusterversion
oc version                      # Server Version 4.22.z, Kubernetes v1.35.z

# 2. Health before any update
oc get co                       # all Available, none Degraded
oc get mcp                      # all Updated, none Degraded
oc get apirequestcounts         # REMOVEDINRELEASE column: APIs your workloads must stop using

# 3. Switch the channel and see what the update service recommends
oc adm upgrade channel stable-5.0
oc adm upgrade                  # lists recommended 5.0 targets for your 4.22.z

# 4. Start the update and watch it
oc adm upgrade --to-latest
oc get clusterversion -w
oc get co
oc get mcp -w
```

If `oc adm upgrade` shows no 5.0 target, update to the latest 4.22 z-stream first and check again.

### Check the container runtime before moving to RHCOS 10

The cluster update to 5.0 does not move the nodes to RHCOS 10. Before you do that step, make sure nothing pins runC:

```bash
# A ContainerRuntimeConfig that sets defaultRuntime: runc blocks the move
oc get containerruntimeconfig -o yaml | grep -i defaultRuntime

# Is the RHEL 10 stream available on this cluster?
oc get osImageStreams/cluster -o yaml | grep rhel-10
```

Remove any `ContainerRuntimeConfig` that sets `defaultRuntime` to `runc`, and any MachineConfig that sets `default_runtime = "runc"` under `/etc/crio/crio.conf.d/`. Then follow "Updating the cluster to RHCOS 10.x" in the Red Hat machine configuration documentation.

## Common Issues

| Issue | Cause | Fix |
|---|---|---|
| No 5.0 version offered | Cluster is not on 4.22, or not on a recent 4.22 z-stream | Update to the latest 4.22.z, then `oc adm upgrade channel stable-5.0` |
| MachineConfigPool `RenderDegraded` after selecting RHCOS 10 | The pool still uses runC | Remove the runC setting, wait for the pool to settle on crun, retry |
| `NUMAResourcesScheduler` is `Degraded` (`InvalidSchedulerImage`) after the update | 5.0 validates the scheduler image and accepts only trusted digest references | Reference the scheduler image by its `sha256` digest, or follow the release notes to trust your image |
| GPU, MOFED or DOCA drivers fail on RHCOS 10 nodes | New kernel and a new RHEL major version | Build the drivers for the target release with its Driver Toolkit image first |

## Best Practices

- Read the release notes for removed and deprecated features, not only the new ones.
- Take an etcd backup before the update.
- Treat the cluster update (4.22 to 5.0) and the node operating system move (RHCOS 9 to RHCOS 10) as two separate changes, each with its own test in staging.
- Check installed Operators for 5.0 support: `oc get csv -A`.
- If you depend on EUS-to-EUS updates and long support terms, compare the 5.0 dates with 4.22 EUS (EUS Term 1 to Jun 30, 2028) before you leave 4.22.

## Key Takeaways

- OpenShift 5.0 went GA on November 3, 2026, with Kubernetes 1.36. There is no OpenShift 4.23.
- Full Support runs to November 30, 2027, and Maintenance Support to November 30, 2028.
- New clusters get RHCOS 10. Updated clusters keep RHCOS 9 until you move all nodes, and you cannot mix or go back.
- runC is deprecated: set crun before you change the node operating system.
- The update starts from 4.22, on the `stable-5.0`, `fast-5.0` or `candidate-5.0` channel.
