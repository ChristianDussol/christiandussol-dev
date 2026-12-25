---
description: >-
  Scale-to-zero watched happening, two Kyverno policies that make it
  non-optional in dev and staging, and a cost calculator that ships with no
  numbers of its own.
---

# Serverless: scale-to-zero economics with Knative

**What it shows.** Scale-to-zero you can watch happen: send traffic, wait sixty seconds, see the pods disappear, send traffic again, see one come back in under a second. Then two Kyverno policies that make it non-optional in dev and staging, with a compliant and a non-compliant service side by side so you watch the admission webhook refuse one.

What sets this one apart is what it refuses to claim. A section on when **not** to use Knative, databases, queues, WebSockets, caches, anything needing instant availability, and a stated cold-start cost of roughly 300 ms to 1 s. The cost calculator ships with no numbers of its own: you feed it your service count, your usage hours, your rate. A tool that declines to tell you what you will save is more useful than one that promises a percentage.

**What it needs.** Minikube and kubectl. Nothing else.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Knative: stop paying for idle Kubernetes pods</td><td><a href="https://medium.com/@christian.dussol/knative-stop-paying-for-idle-kubernetes-pods-ac5e6ec350fa">https://medium.com/@christian.dussol/knative-stop-paying-for-idle-kubernetes-pods-ac5e6ec350fa</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>knative-cost-optimization</td><td><a href="https://github.com/christian-dussol-cloud-native/knative/tree/main/knative-cost-optimization">https://github.com/christian-dussol-cloud-native/knative/tree/main/knative-cost-optimization</a></td></tr><tr><td><h3><i class="fa-file-lines" style="color:$info;">:file-lines:</i></h3></td><td><strong>The writing behind it</strong></td><td>Episode 1: Knative</td><td><a href="../../cloud-native/cncf-project-focus/arc-1-knative.md">arc-1-knative.md</a></td></tr></tbody></table>

## What I learned

Scale-to-zero is not a trade-off you tolerate, it is one you stop thinking about. Once the policy is in place, dev and staging cost nothing overnight and nobody had to change how they work.

The Knative Service object collapses Deployment, Service, HPA and Ingress into one resource. Less YAML to review, and fewer places for a policy to miss something. In a regulated environment that simplification is worth more than the cost saving, because every additional object is another thing an auditor has to trace.

Writing the list of cases where Knative is the wrong answer took longer than documenting where it fits, and it is the part I would keep if I had to cut the rest. A recommendation without a refusal is marketing.

A calculator that ships with no numbers forces the reader to confront their own usage data. Publishing a savings percentage would have been easier, more shareable, and less useful.

The cold start is a cost, not a footnote. Stating it as 300 ms to 1 s is what makes the rest of the argument credible.
