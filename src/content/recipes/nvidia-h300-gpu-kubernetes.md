---
title: "NVIDIA H300 GPU: Not Announced. H100 vs H200 on Kubernetes"
description: "NVIDIA has not announced an H300 GPU: Hopper ends at the H200, followed by Blackwell and Rubin. H100 vs H200 specs and GPU Operator setup on Kubernetes."
publishDate: "2026-05-02"
updatedDate: "2026-11-29"
author: "Luca Berton"
category: "ai"
difficulty: "intermediate"
timeToComplete: "15 minutes"
kubernetesVersion: "1.28+"
tags:
  - "nvidia"
  - "gpu"
  - "h300"
  - "h100"
  - "h200"
  - "inference"
relatedRecipes:
  - "nvidia-gpu-operator-troubleshooting"
  - "gpu-feature-discovery-kubernetes"
  - "h200-nvl4-topology-bandwidth-tiers-kubernetes"
  - "dgx-h100-nvidia-smi-topo-kubernetes"
---

> 💡 **Quick Answer:** NVIDIA has not announced an H300: after the Hopper H200, its data center line moved to Blackwell (B200, GB200, GB300) and then Rubin. For Hopper, H100 (80GB HBM3, 3.35 TB/s) and H200 (141GB HBM3e, 4.8 TB/s) are the production GPUs for Kubernetes AI workloads. Deploy them with GPU Operator + Node Feature Discovery, request via `nvidia.com/gpu: 1`, and use MIG or time-slicing for multi-tenant sharing.

## Is There an NVIDIA H300?

No. The "H" in H100 and H200 stands for the Hopper architecture, and NVIDIA released two Hopper data center GPUs. The generations after Hopper have new letters, not a higher H number:

| Generation | Data center GPUs |
|------------|------------------|
| Hopper | H100, H200 |
| Blackwell | B200 (GB200 systems pair it with Grace CPUs) |
| Blackwell Ultra | B300 (GB300 systems) |
| Rubin | The generation NVIDIA announced after Blackwell |

If a quote, a cloud catalogue or a job description says "H300", ask which part it means. It is usually the H200 (141GB) or a Blackwell GPU. On a cluster, the GPU Feature Discovery label shows the real product name:

```bash
kubectl get nodes -L nvidia.com/gpu.product
```

## The Problem

Choosing the right NVIDIA GPU for Kubernetes AI workloads requires understanding:

- Memory capacity limits (model fits in VRAM?)
- Memory bandwidth (inference tokens/s)
- Interconnect topology (NVLink, NVSwitch for multi-GPU)
- Cost vs performance trade-offs
- Kubernetes scheduling and resource management

## The Solution

### NVIDIA GPU Comparison Matrix

| GPU | Architecture | VRAM | Memory BW | FP16 TFLOPS | NVLink | Use Case |
|-----|-------------|------|-----------|-------------|---------|----------|
| **A100 40GB** | Ampere | 40GB HBM2 | 1.6 TB/s | 312 | 600 GB/s | Training/inference |
| **A100 80GB** | Ampere | 80GB HBM2e | 2.0 TB/s | 312 | 600 GB/s | Large model training |
| **H100 SXM** | Hopper | 80GB HBM3 | 3.35 TB/s | 990 | 900 GB/s | Flagship training |
| **H100 PCIe** | Hopper | 80GB HBM2e | 2.0 TB/s | 756 | 600 GB/s | Inference / edge |
| **H200 SXM** | Hopper | 141GB HBM3e | 4.8 TB/s | 990 | 900 GB/s | Large model inference |
| **B100** | Blackwell | 192GB HBM3e | 8.0 TB/s | 1800 | 1800 GB/s | Next-gen training |
| **B200** | Blackwell | 192GB HBM3e | 8.0 TB/s | 2250 | 1800 GB/s | Flagship next-gen |
| **GB200** | Blackwell | 384GB (2×192) | 16 TB/s | 4500 | NVLink 5 | Superchip |

### Deploy GPUs on Kubernetes

```bash
# 1. Node Feature Discovery: the GPU Operator chart deploys it (nfd.enabled=true by default).
#    If NFD already runs in the cluster, add --set nfd.enabled=false below.

# 2. Install GPU Operator
helm install gpu-operator nvidia/gpu-operator \
  -n gpu-operator --create-namespace \
  --set driver.enabled=true \
  --set toolkit.enabled=true \
  --set devicePlugin.enabled=true \
  --set mig.strategy=single

# 3. Verify GPU nodes
kubectl get nodes -l nvidia.com/gpu.present=true
kubectl describe node gpu-node-1 | grep -A5 "Allocatable:"
#   nvidia.com/gpu: 8
```

### Schedule Pods on Specific GPU Types

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: llm-inference
spec:
  nodeSelector:
    nvidia.com/gpu.product: NVIDIA-H100-80GB-HBM3
  containers:
  - name: inference
    image: nvcr.io/nvidia/pytorch:24.07-py3
    resources:
      limits:
        nvidia.com/gpu: 1
      requests:
        cpu: "4"
        memory: 32Gi
```

```bash
# List available GPU types in cluster
kubectl get nodes -L nvidia.com/gpu.product
# GFD derives the value from the GPU product name, e.g. H100 SXM: NVIDIA-H100-80GB-HBM3
# Copy the exact value from this output into your nodeSelector
```

### Model-to-GPU Sizing Guide

| Model | Params | FP16 Size | Min GPU | Recommended |
|-------|--------|-----------|---------|-------------|
| Llama 3.1 8B | 8B | ~16GB | 1× A100 40GB | 1× H100 |
| Llama 3.1 70B | 70B | ~140GB | 2× H100 80GB | 2× H200 141GB |
| Llama 3.1 405B | 405B | ~810GB | 8× H200 (TP=8) | 8× B200 |
| Mixtral 8×22B | 141B | ~282GB | 4× H100 80GB | 4× H200 |
| GPT-4 class | ~1.8T | ~3.6TB | 64× H100 | 32× B200 |

### Memory Bandwidth Impact on Inference

```
Decode tokens/s (batch 1) ≈ Memory_BW / Weight_bytes   (every token reads all weights once)

Llama 70B FP16 (~140GB of weights), upper bound if the weights fit:
- A100 80GB:  2000 GB/s / 140GB = ~14 tok/s  (does not fit one 80GB GPU: needs TP=2)
- H100 SXM:   3350 GB/s / 140GB = ~24 tok/s  (does not fit one 80GB GPU: needs TP=2)
- H200 SXM:   4800 GB/s / 140GB = ~34 tok/s
- B200:       8000 GB/s / 140GB = ~57 tok/s

For batch inference, compute (TFLOPS) becomes the bottleneck instead.
```

### Multi-GPU Tensor Parallelism

```yaml
# Deploy 70B model across 2× H100 with tensor parallelism
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm-70b
spec:
  replicas: 1
  template:
    spec:
      containers:
      - name: vllm
        image: vllm/vllm-openai:latest
        args:
        - --model=meta-llama/Llama-3.1-70B-Instruct
        - --tensor-parallel-size=2
        - --gpu-memory-utilization=0.95
        resources:
          limits:
            nvidia.com/gpu: 2        # 2 GPUs with NVLink
        ports:
        - containerPort: 8000
```

## Common Issues

**"CUDA out of memory" on model load**

Model doesn't fit in GPU VRAM. Use quantization (INT4/INT8) or increase tensor parallelism across more GPUs.

**NVLink not detected between GPUs**

GPUs must be on the same NVSwitch fabric (SXM form factor). PCIe GPUs use slower PCIe interconnect. Check: `nvidia-smi topo -m`.

**GPU Operator not detecting GPUs**

Check node labels: `kubectl get node <node> -o yaml | grep nvidia`. Ensure GPU drivers match container CUDA version.

## Best Practices

- **H100 SXM for training** — highest compute with NVLink bandwidth
- **H200 for inference** — 141GB VRAM fits larger models without TP
- **Use MIG on H100** for multi-tenant inference workloads
- **Pin GPU type with nodeSelector** — prevent scheduling on wrong GPU
- **Size VRAM for FP16 model + 20% KV cache overhead**

## Key Takeaways

- H100 (80GB, 3.35TB/s) is the current training standard, H200 (141GB, 4.8TB/s) is best for large model inference
- Memory bandwidth determines inference throughput, TFLOPS determines training speed
- Use `nvidia.com/gpu.product` label selector to target specific GPU types
- Model size in FP16 bytes × 1.2 (KV cache) = minimum VRAM needed
- Tensor parallelism across NVLink-connected GPUs for models exceeding single GPU VRAM
