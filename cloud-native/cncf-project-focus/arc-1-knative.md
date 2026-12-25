---
description: >-
  Knative as a serverless substrate: scale-to-zero economics, the Serving and
  Eventing split, and governing ephemeral workloads in a regulated environment.
---

# Episode 1: Knative

**Vendor-Neutral Serverless on Kubernetes**

The first episode of the CNCF Project Focus series examines Knative as a serverless substrate: scale-to-zero economics, the split between Serving and Eventing and the governance challenge of running ephemeral workloads in a regulated environment.

<figure><img src="../../.gitbook/assets/1 (7).png" alt="Episode 1 title card: Knative, vendor-neutral serverless on Kubernetes" width="563"><figcaption></figcaption></figure>

### 📎 Visual companion

[CNCF Project Focus #1: Knative carousel (PDF)](https://github.com/christian-dussol-cloud-native/knative/blob/main/carousel/CNCF%20Project%20Focus%20%231%20-%20Knative.pdf)

### What the episode covers

* The Knative architecture and why it is not just "another FaaS"
* Scale-to-zero as a FinOps lever and the cold-start trade-off
* Kyverno policies to enforce responsible serverless usage
* When Knative is the right answer and when it is not

<div><figure><img src="../../.gitbook/assets/4.png" alt="A trading API active 9am to 6pm on weekdays uses 45 hours a week and is billed for 168; under scale-to-zero it pays for the 45, a 73 percent reduction" width="375"><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/6.png" alt="The scale-to-zero cycle: no traffic and zero pods at no cost, a request triggering a cold start of one to two seconds, pods serving while billing runs, then back to zero after sixty seconds idle" width="375"><figcaption></figcaption></figure></div>

### Read the deep-dive

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Knative: stop paying for idle Kubernetes pods</td><td><a href="https://medium.com/@christian.dussol/knative-stop-paying-for-idle-kubernetes-pods-ac5e6ec350fa">https://medium.com/@christian.dussol/knative-stop-paying-for-idle-kubernetes-pods-ac5e6ec350fa</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>christian-dussol-cloud-native/knative</td><td><a href="https://github.com/christian-dussol-cloud-native/knative">https://github.com/christian-dussol-cloud-native/knative</a></td></tr><tr><td><h3><i class="fa-flask" style="color:$info;">:flask:</i></h3></td><td><strong>Runnable lab</strong></td><td>Serverless: scale-to-zero economics with Knative</td><td><a href="../../labs/infrastructure-foundations/knative-scale-to-zero.md">knative-scale-to-zero.md</a></td></tr></tbody></table>
