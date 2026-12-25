---
description: >-
  HAMi, heterogeneous GPU sharing on Kubernetes: who needs a slice of a GPU, the
  three ways to share one, four components, and the experimental DRA path.
---

# Episode 7: HAMi

**Heterogeneous GPU sharing on Kubernetes.**

Arc 3 asks three questions in order. HAMi answers the first: how do workloads share a GPU?

Kubernetes counts `nvidia.com/gpu` as whole devices. A pod that needs 4000 MiB still gets the entire card, and ten pods with that same small request lock ten GPUs. You pay for ten cards, and your workloads use a fraction of the memory on them.

<figure><img src="../../.gitbook/assets/CNCF Project Focus - HAMi.png" alt="Episode 7 title card: HAMi, heterogeneous GPU sharing on Kubernetes"><figcaption></figcaption></figure>

### 📎 Visual companion

[CNCF Project Focus #7: HAMi carousel (PDF)](https://github.com/christian-dussol-cloud-native/hami/blob/main/carousel/cncf-project-focus-07-hami.pdf)

### What the episode covers

* **Who actually needs a slice.** Small-model inference, notebooks, dev and CI are a good fit. Large-model serving depends, since vLLM targets 90% of GPU memory by default and wants sizing before sharing. Large-model training is a poor fit: a job that keeps every compute unit busy gains nothing from being split
* **What HAMi is.** Heterogeneous AI computing virtualization middleware: an open source platform for managing heterogeneous AI computing devices in Kubernetes clusters, which lets several containers and workloads share a device. CNCF Sandbox in August 2024, Incubating since July 2026, with v2.9.0 used in this episode's labs
* **The mechanism in four steps.** EXPOSE, SHARE, LIMIT, MEASURE. Each physical GPU is registered as ten schedulable slots by default. Two pods with the same `nvidia.com/gpumem` request land on the same card. And `nvidia-smi` inside the container reports the ceiling it was given rather than the 15360 MiB the card actually has
* **The DRA path, marked experimental.** The same slice requested through a `ResourceClaim` instead. DRA replaces the scheduling path, and HAMi-core still enforces the limits in the container

<div><figure><img src="../../.gitbook/assets/7 (1).png" alt="Three ways to share a GPU: time-slicing, where pods take turns and nothing stops one from using all the memory; MIG, which splits the card physically but only on recent NVIDIA hardware such as A100 and H100; and software partitioning, where a library inside each container enforces memory and compute limits, leaving cache and memory bandwidth unpartitioned" width="375"><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/9 (1).png" alt="HAMi&#x27;s four components: a mutating webhook sets the HAMi scheduler on GPU pods at admission, a scheduler extender picks a GPU with room and writes the allocation, a device plugin registers the GPU on the node and injects HAMi-core, and HAMi-core enforces the limits inside the container" width="375"><figcaption></figcaption></figure></div>

### Read the deep-dive

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Understanding HAMi: how Kubernetes pods share a GPU</td><td><a href="https://medium.com/@christian.dussol/understanding-hami-how-kubernetes-pods-share-a-gpu-825a879b6e30">https://medium.com/@christian.dussol/understanding-hami-how-kubernetes-pods-share-a-gpu-825a879b6e30</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>christian-dussol-cloud-native/hami</td><td><a href="https://github.com/christian-dussol-cloud-native/hami">https://github.com/christian-dussol-cloud-native/hami</a></td></tr><tr><td><h3><i class="fa-flask" style="color:$info;">:flask:</i></h3></td><td><strong>Official labs</strong></td><td>project-hami.io/tutorials</td><td><a href="https://project-hami.io/tutorials">https://project-hami.io/tutorials</a></td></tr></tbody></table>

### Run it yourself

The episode points at the official HAMi labs rather than at a lab of my own, and every output in the carousel carries the lab it came from. Lab 2 runs on a laptop with a fake GPU and no hardware. Labs 1 and 3 need one cloud VM with a T4. Lab 4 covers the DRA path, on Kubernetes 1.34 or later with the `DRAConsumableCapacity` feature gate.
