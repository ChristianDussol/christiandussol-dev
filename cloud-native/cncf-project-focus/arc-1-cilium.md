---
description: >-
  eBPF rewrote the Kubernetes networking layer. Cilium as the reference
  implementation: kube-proxy replacement, kernel-speed policy, and the iptables
  confusion.
---

# Episode 3: Cilium

**Kernel-Native Kubernetes Networking.**

eBPF is the technology that quietly rewrote the Kubernetes networking layer. This episode dissects Cilium as the reference implementation: what it replaces, what it enables and the common misconception about where iptables actually lives.

<figure><img src="../../.gitbook/assets/1.png" alt="Episode 3 title card: Cilium, kernel-native Kubernetes networking" width="563"><figcaption></figcaption></figure>

### 📎 Visual companion

[CNCF Project Focus #3: Cilium carousel (PDF)](https://github.com/christian-dussol-cloud-native/cilium/blob/main/carousel/CNCF%20Project%20Focus%20%233%20-%20Cilium.pdf)

### What the episode covers

* eBPF fundamentals without the marketing gloss
* kube-proxy replacement and why that matters at scale
* Network policy enforcement at kernel speed
* The iptables confusion: userspace configuration vs. kernel execution

<figure><img src="../../.gitbook/assets/4 (1).png" alt="The optimised kernel path: traffic from one pod to another has its network policy checked inside the Linux kernel by eBPF, which handles security, routing and observability on the same pass" width="375"><figcaption></figcaption></figure>

### Read the deep-dive

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Cilium: eliminating the hidden network overhead in Kubernetes, in AWS in Plain English</td><td><a href="https://aws.plainenglish.io/cilium-eliminating-the-hidden-network-overhead-in-kubernetes-cfa6ac10d084">https://aws.plainenglish.io/cilium-eliminating-the-hidden-network-overhead-in-kubernetes-cfa6ac10d084</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>christian-dussol-cloud-native/cilium</td><td><a href="https://github.com/christian-dussol-cloud-native/cilium">https://github.com/christian-dussol-cloud-native/cilium</a></td></tr><tr><td><h3><i class="fa-flask" style="color:$info;">:flask:</i></h3></td><td><strong>Runnable lab</strong></td><td>Networking: eBPF, policy and observability</td><td><a href="../../labs/infrastructure-foundations/cilium-ebpf-networking.md">cilium-ebpf-networking.md</a></td></tr></tbody></table>
