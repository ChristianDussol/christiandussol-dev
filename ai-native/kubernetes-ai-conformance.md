---
description: >-
  The CNCF program that ends the fragmentation of AI on Kubernetes. DRA, gang
  scheduling, inference routing, and what portability means for sovereignty.
---

# Kubernetes AI Conformance

## The end of the AI infrastructure wild west

Every vendor had approached AI on Kubernetes differently. Proprietary GPU scheduling, incompatible allocation models, platform-specific monitoring. A workload built on one platform needed a rewrite to run on another. Eighty-two percent of organizations are building custom AI solutions and fifty-eight percent run them on Kubernetes, which made the fragmentation expensive rather than merely annoying.

In November 2025 the CNCF launched the Certified Kubernetes AI Conformance Program. This is a technical deep-dive into what it actually requires, and what it changes for platform teams.

### What the article covers

* **The fragmentation problem, concretely.** A distributed training job needs eight GPUs. Six get allocated, two do not. The job cannot proceed and the six GPUs are locked. That deadlock is why teams over-provision by forty to fifty percent
* **Dynamic Resource Allocation.** GPUs claimed the way PersistentVolumeClaims work, with flexible sharing, fine-grained memory allocation, and no vendor-specific configuration
* **All-or-nothing scheduling.** Kueue and Volcano, and why gang scheduling is the difference between a training job that runs and eight GPUs sitting idle behind a partial allocation
* **Gateway API inference extension.** Model-aware routing, header-based selection for OpenAI-compatible APIs, and traffic splitting for A/B testing new model versions
* **Standardized monitoring.** GPU utilization, memory, temperature, power, inference latency, queue depth. A Grafana dashboard that works on any conformant platform without a rewrite
* **The FinOps consequence.** Portable cost models. You can finally compare platforms on the same terms, and chargeback stops being a bespoke engineering project
* **The European angle.** Kubermatic, SUSE, Gardener and Giant Swarm certified in v1.0. Portability is the foundation of digital sovereignty, and for regulated industries that is not an abstract point

### Read

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Kubernetes AI Conformance: Technical Deep-Dive and Strategic Implications</td><td><a href="https://medium.com/@christian.dussol/kubernetes-ai-conformance-technical-deep-dive-strategic-implications-e6748e281ad1">https://medium.com/@christian.dussol/kubernetes-ai-conformance-technical-deep-dive-strategic-implications-e6748e281ad1</a></td></tr><tr><td><img src="../.gitbook/assets/cncf-icon-32.svg" alt="CNCF" data-size="line"></td><td><strong>The announcement</strong></td><td>CNCF Launches Certified Kubernetes AI Conformance Program, 11 November 2025</td><td><a href="https://www.cncf.io/announcements/2025/11/11/cncf-launches-certified-kubernetes-ai-conformance-program/">https://www.cncf.io/announcements/2025/11/11/cncf-launches-certified-kubernetes-ai-conformance-program/</a></td></tr><tr><td><picture><source srcset="../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>The program itself</strong></td><td>cncf/k8s-ai-conformance, where the requirements and the certified platforms live</td><td><a href="https://github.com/cncf/k8s-ai-conformance">https://github.com/cncf/k8s-ai-conformance</a></td></tr><tr><td><img src="../.gitbook/assets/kubernetes-icon-32.svg" alt="Kubernetes" data-size="line"></td><td><strong>Kubernetes as AI Substrate</strong></td><td>The three primitives it requires, hands-on</td><td><a href="kubernetes-as-ai-substrate/">kubernetes-as-ai-substrate</a></td></tr></tbody></table>
