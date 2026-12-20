---
description: >-
  Serverless economics, a universal control plane and eBPF networking. Three
  labs where the governance layer decides whether the technology is safe to
  adopt.
---

# Infrastructure foundations

The first arc of CNCF Project Focus, made runnable. Serverless, control planes and networking, each with the policy layer that makes it safe to adopt rather than merely interesting.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><img src="../../.gitbook/assets/knative-icon-32.svg" alt="Knative" data-size="line"></td><td><strong>Serverless: scale-to-zero economics with Knative</strong></td><td>Pods disappear after sixty seconds and come back in under one. Two Kyverno policies make it non-optional in dev and staging. Minikube, nothing else.</td><td><a href="knative-scale-to-zero.md">knative-scale-to-zero.md</a></td></tr><tr><td><img src="../../.gitbook/assets/crossplane-icon-32.svg" alt="Crossplane" data-size="line"></td><td><strong>Control plane: one API across three clouds with Crossplane</strong></td><td>A database defined once in business terms, then provisioned on three clouds by changing a single label. The one lab here that needs a cloud account.</td><td><a href="crossplane-control-plane.md">crossplane-control-plane.md</a></td></tr><tr><td><img src="../../.gitbook/assets/cilium-icon-32.svg" alt="Cilium" data-size="line"></td><td><strong>Networking: eBPF, policy and observability with Cilium</strong></td><td>Hubble shows a connection being dropped rather than inferred from a timeout, and Kyverno generates the default-deny policy nobody has to remember to apply.</td><td><a href="cilium-ebpf-networking.md">cilium-ebpf-networking.md</a></td></tr></tbody></table>
