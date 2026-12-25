---
description: >-
  InferencePool, Endpoint Picker and InferenceObjective wired together on Kind,
  with a vLLM simulator standing in for a model server.
---

# Routing: model-aware inference routing with GAIE and agentgateway

**What it shows.** The three GAIE primitives wired together on Kind: an InferencePool grouping model servers, an Endpoint Picker the Gateway consults over ext-proc before every request, and an InferenceObjective declaring which workload wins when capacity is contended. A vLLM simulator stands in for a model server, so none of it needs a GPU.

The moment that lands is the response header. `x-inference-pod` names the exact pod the Endpoint Picker chose, so the routing decision stops being a claim you read and becomes something you can point at.

The InferenceObjective is the part worth dwelling on from a regulated seat. Priority between tenants expressed as a reviewable Kubernetes object rather than buried in code, which is the inference-layer echo of DRA's prioritized list.

**What it needs.** Kind, cloud-provider-kind, Helm and curl. No GPU, no cloud.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Why Your Load Balancer Doesn't Understand AI Traffic (and What Fixes It)</td><td><a href="https://medium.com/@christian.dussol/why-your-load-balancer-doesnt-understand-ai-traffic-and-what-fixes-it-f446e8a3e3c1">https://medium.com/@christian.dussol/why-your-load-balancer-doesnt-understand-ai-traffic-and-what-fixes-it-f446e8a3e3c1</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>gateway-api-inference-extension</td><td><a href="https://github.com/christian-dussol-ai-native/gateway-api-inference-extension">https://github.com/christian-dussol-ai-native/gateway-api-inference-extension</a></td></tr><tr><td><h3><i class="fa-file-lines" style="color:$info;">:file-lines:</i></h3></td><td><strong>The writing behind it</strong></td><td>Routing: Gateway API Inference Extension</td><td><a href="../../ai-native/kubernetes-as-ai-substrate/routing-gateway-api-inference-extension.md">routing-gateway-api-inference-extension.md</a></td></tr></tbody></table>

## What I learned

How little of this is new, and that is the good news. It is the Gateway API a platform team already runs, with three inference-aware objects added. No new control plane, no new permission model, no separate operational story. The adoption cost for an organisation that already has Gateway API is measured in objects, not in migrations.

InferenceObjective is the piece I did not expect to care about most. Priority between tenants becomes a declarative object you can review in a pull request and show to an auditor, rather than a heuristic living inside a router. Under contention, the reason production was served before sandbox work is written down.

And the existence of a vLLM simulator is quietly a gift to the ecosystem. Learning a control plane without paying for the data plane is what makes this floor approachable at all.

{% hint style="warning" icon="circle-minus" %}
The simulator cannot demonstrate the reason GAIE exists. Smarter routing that cuts latency and lifts GPU utilisation is precisely what a fake backend under no real load cannot show. This lab proves the plumbing works; whether the intelligence pays off is a question only a GPU cluster under load can answer. That is the honest line between what I tested and what I read.
{% endhint %}

The operational reality of beta software also stopped being abstract: a `gateway-channel` conflict in cloud-provider-kind cost real time, and no quickstart warns about it.
