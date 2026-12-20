---
description: >-
  Three mock GPU tiers and a firstAvailable claim, with a script that makes the
  top tier unavailable so you can watch the scheduler descend.
---

# Allocation: walking the Prioritized List cascade with DRA

**What it shows.** Three mock GPU tiers (H100, A100, L4) and a claim that says `firstAvailable`. Then a script that makes the top tier unavailable and lets you watch the scheduler descend: H100 gone, the pod lands on A100; A100 gone, it lands on L4. Declarative hardware heterogeneity, observed rather than described.

It runs on Kind with the SIG Node example driver, so the GPUs are simulated. The tutorial says so plainly: the scheduling and allocation are real, no CUDA workload runs. Swap in NVIDIA's driver in production and the manifests do not change, which is the whole point of a standard primitive.

**What it needs.** Kind, Docker, about 4 GB of RAM and thirty minutes. No GPU, no cloud, no cost.

→ [dra-prioritized-list-tutorial](https://github.com/christian-dussol-ai-native/dynamic-resource-allocation/tree/main/dra-prioritized-list-tutorial)

📄 The writing behind it: [Allocation: DRA](../../ai-native/kubernetes-as-ai-substrate/allocation-dra.md)

## What I learned

Prioritized lists give a workload something it never had: the ability to degrade instead of fail. Before, a claim for a specific accelerator either matched or the pod stayed Pending. Expressing an acceptable fallback in the manifest turns a scheduling failure into a scheduling decision, and that changes what you can promise a team about capacity.

The PersistentVolumeClaim analogy is not a teaching device, it is the actual design. Anyone who has requested storage in Kubernetes already knows how to request a GPU under DRA, which means the conceptual cost of adopting this is close to zero for a platform team.

And the barrier to learning accelerator scheduling has collapsed. A year ago this needed hardware. It now needs Kind and thirty minutes.

My first instinct for testing the cascade was wrong, and the correction is the lesson. Deleting a DeviceClass does not trigger the fallback: the scheduler expects the referenced class to exist and descends when no matching device is available within it. The wrong approach taught me more about the mechanism than the right one would have.

Simulated accelerators are enough to learn the allocation semantics, because the semantics are the standard. What changes in production is the driver underneath, not the manifests on top. That is the promise of a portable primitive, and it is testable on a laptop.
