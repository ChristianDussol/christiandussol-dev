---
description: >-
  Fluid, dataset orchestration and caching on Kubernetes: who needs a cache,
  four ways to feed a pod, the mechanism, and what Fluid does not do.
---

# Episode 8: Fluid

**Dataset orchestration and caching on Kubernetes.**

The arc's second question: how do workloads get their data?

A Job copies 443.5 MiB of files from a remote Apache mirror. The first read takes just over a minute, because every byte travels from remote storage. Without a shared cache, every new pod, every replica and every epoch pays that cost again.

The China Merchants Bank case study puts it in one line: "when data is not ready, allocated accelerators wait." Once the GPU is shared, a GPU waiting on data is the next thing being wasted.

<figure><img src="../../.gitbook/assets/CNCF Project Focus - Fluid.png" alt="Episode 8 title card: Fluid, elastic data abstraction and acceleration for big data and AI applications in the cloud"><figcaption></figcaption></figure>

### 📎 Visual companion

[CNCF Project Focus #8: Fluid carousel (PDF)](https://github.com/christian-dussol-cloud-native/fluid/blob/main/carousel/cncf-project-focus-08-fluid.pdf)

### What the episode covers

* **Who needs a cache.** Training datasets, re-read every epoch. Model weights, loaded by every new replica. Checkpoints, read back to evaluate and deploy. Data read once is the case where it depends, because it stays cold unless something preloads it
* **What Fluid is, in its own words.** "Fluid is an open source Kubernetes-native Distributed Dataset Orchestrator and Accelerator for data-intensive applications, such as big data and AI applications." First commit in July 2020, CNCF Sandbox in April 2021, Incubating since January 2026
* **What it turns into Kubernetes objects.** Fluid does not replace your storage. It takes a cache engine, Alluxio or JuiceFS among others, and makes it declarable: DECLARE where the data is, CACHE a copy close by, PRELOAD it before the pod starts, PLACE the pod next to it

{% hint style="warning" icon="circle-minus" %}
**And what it does not do.** It is not a storage system, and not a cache engine itself. The first read stays cold unless the data is preloaded. The cache is bounded, 4 GiB in the tutorials. And acceleration depends on the runtime, because not every runtime caches.
{% endhint %}

<figure><img src="../../.gitbook/assets/7 (2).png" alt="Four ways to feed a pod: a direct PVC where every read is remote, an init container that copies the data first, a shared cache you run and operate yourself, and Fluid, a cache engine orchestrated by Kubernetes" width="375"><figcaption></figcaption></figure>

### Read the deep-dive

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Understanding Fluid: how Kubernetes pods get their data next to the GPU</td><td><a href="https://medium.com/@christian.dussol/understanding-fluid-how-kubernetes-pods-get-their-data-next-to-the-gpu-f91fb67222e9">https://medium.com/@christian.dussol/understanding-fluid-how-kubernetes-pods-get-their-data-next-to-the-gpu-f91fb67222e9</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>christian-dussol-cloud-native/fluid</td><td><a href="https://github.com/christian-dussol-cloud-native/fluid">https://github.com/christian-dussol-cloud-native/fluid</a></td></tr><tr><td><h3><i class="fa-flask" style="color:$info;">:flask:</i></h3></td><td><strong>Official tutorials</strong></td><td>fluid-cloudnative.github.io/docs</td><td><a href="https://fluid-cloudnative.github.io/docs">https://fluid-cloudnative.github.io/docs</a></td></tr></tbody></table>

### Run it yourself

Four official tutorials, in the order the episode follows them. Quick Start installs Fluid on a cluster. Accelerate Data Accessing (POSIX) reads the same data twice. Data Preloading warms the cache before the pod starts. Cache Co-locality runs the pod next to its cache. The timings in the carousel come from those tutorials, with the caveat the documentation itself states: they depend on your network environment.
