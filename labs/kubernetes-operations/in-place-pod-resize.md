---
description: >-
  CPU changed live on a running pod with zero restarts, and the quotas,
  LimitRanges and Kyverno rules deployed before it.
---

# Resize: vertical scaling without the restart

**What it shows.** CPU changed live on a running pod, 0.5 to 1.5 and back down to 0.3, with zero restarts throughout. Then the part that matters more: quotas, LimitRanges and Kyverno refusing a resize that would have gone too far, and new namespaces getting their quota generated automatically.

The README states the risk plainly rather than selling the feature. Anyone with permission on the resize subresource can starve a cluster, so the demo deploys the guardrails first and the resize second.

**What it needs.** A cluster running Kubernetes 1.33 or later with containerd, plus Kyverno.

_Last validated against Kubernetes 1.33. The feature has evolved since; treat the lab as a snapshot of that release._

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Kubernetes 1.33: How In-Place Pod Resize Brings Significant Improvement to Vertical Scaling</td><td><a href="https://medium.com/@christian.dussol/kubernetes-1-33-how-in-place-pod-resize-brings-significant-improvement-to-vertical-scaling-7a2da0380b7d">https://medium.com/@christian.dussol/kubernetes-1-33-how-in-place-pod-resize-brings-significant-improvement-to-vertical-scaling-7a2da0380b7d</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>k8s-pod-resize-demo</td><td><a href="https://github.com/christian-dussol-cloud-native/kubernetes/tree/main/demo-features/1.33/k8s-pod-resize-demo">https://github.com/christian-dussol-cloud-native/kubernetes/tree/main/demo-features/1.33/k8s-pod-resize-demo</a></td></tr><tr><td><h3><i class="fa-file-lines" style="color:$info;">:file-lines:</i></h3></td><td><strong>The writing behind it</strong></td><td>Vertical scaling without the restart</td><td><a href="../../cloud-native/kubernetes/vertical-scaling-without-the-restart.md">vertical-scaling-without-the-restart.md</a></td></tr></tbody></table>

## What I learned

Watching CPU change on a running pod with the restart counter staying at zero is genuinely satisfying, and it closes a real gap. Right-sizing used to mean choosing between a bad estimate kept forever and a restart nobody wanted to schedule. Now the estimate can be wrong and corrected, which lowers the cost of getting it wrong in the first place.

It also completes the scaling picture rather than competing with it. HPA adds pods, Cluster Autoscaler adds nodes, and vertical resize finally changes what a single pod has. A memory leak was never a replica problem, and until this existed there was no honest answer to it.

The governance turned out to be simpler than expected: LimitRange, ResourceQuota and Kyverno already knew how to cap this. No new mechanism, just the existing controls pointed at a new verb.

Resize is a subresource, which means permission to resize is permission to consume. RBAC on `pods/resize` deserves as much attention as the LimitRange that caps the value, and it is the control most likely to be forgotten because the feature looks like a convenience rather than a privilege.

Deploying the guardrails before the demo was not presentation order. It was the only safe order.
