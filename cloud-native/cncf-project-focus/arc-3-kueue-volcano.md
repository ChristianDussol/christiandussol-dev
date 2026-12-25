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

<figure><img src="../../.gitbook/assets/CNCF Project Focus - Kueue Volcano.png" alt="Episode 9 title card: Kueue and Volcano, admit the whole job or none of it"><figcaption></figcaption></figure>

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

<figure><img src="../../.gitbook/assets/5 (1).png" alt="Three components can enforce the same rule, each in its own way: Kueue decides at admission when a job may start rather than which node it runs on, Volcano is a separate scheduler with queues and fair sharing on top, and the built-in kube-scheduler offers gang scheduling in beta and off by default" width="375"><figcaption></figcaption></figure>

### Read the deep-dive

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Understanding Kueue and Volcano: how a distributed job gets all its GPUs at once</td><td><a href="https://medium.com/@christian.dussol/understanding-kueue-and-volcano-how-a-distributed-job-gets-all-its-gpus-at-once-6d3b104a6de6">https://medium.com/@christian.dussol/understanding-kueue-and-volcano-how-a-distributed-job-gets-all-its-gpus-at-once-6d3b104a6de6</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>christian-dussol-cloud-native/kueue-volcano</td><td><a href="https://github.com/christian-dussol-cloud-native/kueue-volcano">https://github.com/christian-dussol-cloud-native/kueue-volcano</a></td></tr><tr><td><h3><i class="fa-flask" style="color:$info;">:flask:</i></h3></td><td><strong>Kueue quick start</strong></td><td>kueue.sigs.k8s.io</td><td><a href="https://kueue.sigs.k8s.io">https://kueue.sigs.k8s.io</a></td></tr><tr><td><h3><i class="fa-flask" style="color:$info;">:flask:</i></h3></td><td><strong>Volcano quick start</strong></td><td>volcano.sh</td><td><a href="https://volcano.sh">https://volcano.sh</a></td></tr></tbody></table>

### Run it yourself

Two official quick starts, no GPU needed. The Kueue Quick Start runs a job through a queue. The Volcano Quick Start, Deploy a Volcano Job, starts three pods as one group.

### Closing the arc

HAMi shares the GPU, Fluid feeds it, Kueue and Volcano decide who gets in. China Merchants Bank runs Kueue, HAMi and Fluid together in one platform, and its CNCF case study says the gain "cannot be attributed to any single component". Next comes the Cloud Native AI Inference arc: from running jobs to serving and routing models, with agents on the Platform arc after it.
