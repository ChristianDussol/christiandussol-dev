---
description: >-
  Kueue and Volcano, gang scheduling on Kubernetes: why half-started jobs
  deadlock, three components that enforce all-or-nothing, and what they do not
  do.
---

# Episode 9: Kueue and Volcano

**Gang scheduling and batch admission on Kubernetes.**

The arc's third question: when is a workload admitted?

A distributed AI training job needs all its GPUs at once. By default, Kubernetes places pods one at a time. Two jobs, 8 GPUs: each holds 4 and waits for 4 more, and both can wait forever. From the Kueue documentation: "two such jobs can deadlock by each holding a fraction of the resources the other needs."

<figure><img src="../../.gitbook/assets/CNCF Project Focus - Kueue Volcano.png" alt=""><figcaption></figcaption></figure>

### 📎 Visual companion

[CNCF Project Focus #9: Kueue and Volcano carousel (PDF)](https://github.com/christian-dussol-cloud-native/kueue-volcano/blob/main/carousel/cncf-project-focus-09-kueue-volcano.pdf)

### What the episode covers

* **The primitive: gang scheduling.** "Gang scheduling ensures that a group of Pods are scheduled on an 'all-or-nothing' basis." No half-started job holds GPUs it cannot use
* **What Kueue is.** "Kueue is a Kubernetes-native queueing and scheduling system that decides when, where and how your training, inference and batch workloads run." It decides when a job starts and on which resources; kube-scheduler picks the node
* **Admit only when the quota fits.** SUBMIT, QUEUE, ADMIT, RUN: the job waits, suspended, until the quota for all its pods can be reserved at once. And look at where the GPUs are: quota counts GPUs in total, while a pod needs its GPUs on one node
* **What Volcano is.** "A Kubernetes native system for high-performance workloads." It places a job's pods as one PodGroup, and below the minimum it places none

{% hint style="warning" icon="circle-minus" %}
**And what they do not do.** Kueue does not pick the node. Quota is not placement: without topology-aware scheduling, an admitted job can still get stuck. Native gang scheduling is off by default, in beta since Kubernetes v1.37 behind a feature gate. And Volcano only schedules the pods that name it; other pods keep using kube-scheduler.
{% endhint %}

### Three ways to enforce all-or-nothing

Admission decides when a job may start. Scheduling decides where its pods land. The three mechanisms sit at different points on that line.

| Mechanism      | What it decides                                                                                      | Where it stands                                                                                                       |
| -------------- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Kueue          | Admission only: when a job may start, and against which quota. Node choice is left to kube-scheduler | Kubernetes subproject owned by SIG Scheduling, v0.20.4 released in October 2026                                       |
| Volcano        | Both: enqueue gates pod creation, and the gang plugin places the pods as one group                   | Created in March 2019, CNCF Sandbox on 9 April 2020, Incubating since 21 March 2022, v1.16.0 released in October 2026 |
| kube-scheduler | Placement only: wait, reach the quorum, place all the pods in one decision                           | Built in, beta since Kubernetes v1.37, off by default behind a feature gate                                           |

### Read the deep-dive

→ [Understanding Kueue and Volcano: how a distributed job gets all its GPUs at once](https://medium.com/@christian.dussol/understanding-kueue-and-volcano-how-a-distributed-job-gets-all-its-gpus-at-once-6d3b104a6de6)

### Run it yourself

Two official quick starts, no GPU needed. The Kueue Quick Start runs a job through a queue. The Volcano Quick Start, Deploy a Volcano Job, starts three pods as one group.

→ [kueue.sigs.k8s.io](https://kueue.sigs.k8s.io) · [volcano.sh](https://volcano.sh) · [GitHub repository](https://github.com/christian-dussol-cloud-native/kueue-volcano)

### Closing the arc

HAMi shares the GPU, Fluid feeds it, Kueue and Volcano decide who gets in. China Merchants Bank runs Kueue, HAMi and Fluid together in one platform, and its CNCF case study says the gain "cannot be attributed to any single component". Next comes the Cloud Native AI Inference arc: from running jobs to serving and routing models, with agents on the Platform arc after it.
