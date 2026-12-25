---
description: >-
  The scheduler already knows how to ask about power, it is still waiting for
  the vocabulary. And the gap between a declared figure and a measured one.
---

# Kubernetes and the Missing Half of Energy-Aware Scheduling

**KubeCon Japan 2026.** Most sustainability talks open with a graph of emissions. Faseela K (Ericsson) and Sunyanan Choochotkaew (IBM Research) opened with an investor, quoting the CNCF's Jonathan Bryce on energy efficiency becoming a signal the market reads. What follows is an engineering problem with a deadline set by someone other than engineers.

The demo carries the argument. Four nodes named for their power profile, inference pods landing mostly on the hungry ones because nothing in the scheduling decision knows about power. Then the ResourceSlice, where a vendor publishes capacity in memory and CPU and nothing at all about energy. Then Kepler, reporting GPU joules for one vendor and silence for another, because it depends on vendor-specific APIs. Three things, one conclusion: **the scheduler already knows how to ask, it is still waiting for the vocabulary.**

Their proposal is that vendors describe power characteristics in the ResourceSlice, which makes DRA less an allocation API than Kubernetes' contract with hardware vendors. The control plane stays generic, the vendor publishes what only it can know, and the scheduler queries rather than infers.

The distinction that matters from a regulated seat is the one they drew between declared and measured. For scheduling, the vendor's declared figure is enough. For reporting it is not: TDP is a cooling design number, not a consumption reading, and multiplying it by hours produces something no auditor will accept. That gap will be somebody's problem, and it will not be the vendor's.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>KubeCon highlight: Kubernetes and the missing half of energy-aware scheduling</td><td><a href="https://medium.com/@christian.dussol/kubecon-highlight-kubernetes-and-the-missing-half-of-energy-aware-scheduling-2b6feb01c209">https://medium.com/@christian.dussol/kubecon-highlight-kubernetes-and-the-missing-half-of-energy-aware-scheduling-2b6feb01c209</a></td></tr><tr><td><h3><i class="fa-linkedin" style="color:$primary;">:linkedin:</i></h3></td><td><strong>LinkedIn Pulse</strong></td><td>The same piece on LinkedIn</td><td><a href="https://www.linkedin.com/pulse/kubecon-highlight-kubernetes-missing-half-scheduling-christian-dussol-s4m3e/">https://www.linkedin.com/pulse/kubecon-highlight-kubernetes-missing-half-scheduling-christian-dussol-s4m3e/</a></td></tr><tr><td><h3><i class="fa-video" style="color:$primary;">:video:</i></h3></td><td><strong>Session recording</strong></td><td>The talk this field note is about</td><td><a href="https://youtu.be/m28qOWSEMMc">https://youtu.be/m28qOWSEMMc</a></td></tr></tbody></table>
