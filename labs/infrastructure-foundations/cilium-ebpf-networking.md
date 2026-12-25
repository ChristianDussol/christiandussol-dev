---
description: >-
  eBPF in place of iptables, three layers of policy from L3 to L7, and a PCI-DSS
  payment architecture where the default-deny policy is generated on namespace
  creation.
---

# Networking: eBPF, policy and observability with Cilium

**What it shows.** Cilium replacing iptables with eBPF, then three layers of policy on top: L3 deny-all, L4 port filtering, L7 HTTP method filtering. Hubble gives you the network view without an agent, so you watch a connection get dropped rather than inferring it from a timeout.

The part worth your time is the last third. A PCI-DSS payment architecture with treasury and trading namespaces, where Kyverno auto-generates the default-deny policy on namespace creation and refuses any pod missing its cost-centre labels. Zero Trust that nobody has to remember to apply.

**What it needs.** Minikube, 4 CPU and 8 GB. No cloud account.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Cilium: eliminating the hidden network overhead in Kubernetes, in AWS in Plain English</td><td><a href="https://aws.plainenglish.io/cilium-eliminating-the-hidden-network-overhead-in-kubernetes-cfa6ac10d084">https://aws.plainenglish.io/cilium-eliminating-the-hidden-network-overhead-in-kubernetes-cfa6ac10d084</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>cilium-first-sample</td><td><a href="https://github.com/christian-dussol-cloud-native/cilium/tree/main/cilium-first-sample">https://github.com/christian-dussol-cloud-native/cilium/tree/main/cilium-first-sample</a></td></tr><tr><td><h3><i class="fa-file-lines" style="color:$info;">:file-lines:</i></h3></td><td><strong>The writing behind it</strong></td><td>Episode 3: Cilium</td><td><a href="../../cloud-native/cncf-project-focus/arc-1-cilium.md">arc-1-cilium.md</a></td></tr></tbody></table>

## What I learned

Hubble changed what I could see rather than what I could configure. Watching a connection get dropped is a different kind of knowledge from reading that it should have been, and it turned network policy from something I reasoned about into something I observed.

L7 policy is the capability I underestimated. Allowing GET on a payment API while refusing POST, expressed in a Kubernetes object rather than in a service mesh sidecar, is a segmentation control an auditor can read directly. That is a shorter conversation than explaining an Envoy filter chain.

Generating the default-deny policy when a namespace is created, rather than asking a team to apply one, is the difference between a secure default and a security control that depends on memory. It is the version that survives turnover.

{% hint style="warning" icon="circle-minus" %}
One correction I owe the reader. The performance comparison in the repository, iptables against eBPF, reports orders of magnitude that circulate widely in this ecosystem. They are not measurements I took, and I should have said so when I wrote them. They are directionally useful for framing the argument and they should not be cited as data.
{% endhint %}
