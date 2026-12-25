---
description: >-
  Inference backends are not interchangeable. Each pod carries its own cache,
  queue and load. Routing has to read live state, not spread traffic blindly.
---

# Routing: Gateway API Inference Extension

<figure><img src="https://3864580007-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F782Y46kG3IDKMjaaCmCh%2Fuploads%2F3SwTVXLIZTB5u5cI0AOV%2FLinkedIn%20Cover.png?alt=media&#x26;token=2db3d26c-aa5b-42bd-a598-111328ea0bd3" alt=""><figcaption></figcaption></figure>

**Why your load balancer doesn't understand AI traffic.**

### The routing floor: sending each request to the right pod.

Once a model is served across many pods, a request has to reach one of them. The instinct is a load balancer.

For inference, that instinct is wrong. Load balancing assumes the backends are interchangeable, and inference backends are not. Each pod carries its own KV cache, its own queue depth, its own load. And a one-token prompt is not the same workload as a long-context request, so treating them as equivalent units of traffic is a category error before it is a performance problem.

The Gateway API Inference Extension adds a per-request scheduler to the gateway, one that reads live pod state and places each request where it will actually run best. **It does not spread traffic. It routes with intent.**

### What the article covers

* Why round-robin and least-connections fail on inference traffic, concretely
* The KV cache: the reusable state a model builds while reading a prompt, and why reusing it means the expensive prefill stops being recomputed
* The per-request scheduler, and what live pod state it reads to make a placement decision
* How priority becomes declarative: under contention, an explicit object decides that production traffic is served before sandbox work, as config rather than buried in code

### Read

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Why your load balancer doesn't understand AI traffic (and what fixes it)</td><td><a href="https://medium.com/@christian.dussol/why-your-load-balancer-doesnt-understand-ai-traffic-and-what-fixes-it-f446e8a3e3c1">https://medium.com/@christian.dussol/why-your-load-balancer-doesnt-understand-ai-traffic-and-what-fixes-it-f446e8a3e3c1</a></td></tr><tr><td><h3><i class="fa-linkedin" style="color:$primary;">:linkedin:</i></h3></td><td><strong>LinkedIn Pulse</strong></td><td>The same piece on LinkedIn</td><td><a href="https://www.linkedin.com/pulse/why-your-load-balancer-doesnt-understand-ai-traffic-what-dussol-1njxe/">https://www.linkedin.com/pulse/why-your-load-balancer-doesnt-understand-ai-traffic-what-dussol-1njxe/</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub</strong></td><td>christian-dussol-ai-native/gateway-api-inference-extension</td><td><a href="https://github.com/christian-dussol-ai-native/gateway-api-inference-extension">https://github.com/christian-dussol-ai-native/gateway-api-inference-extension</a></td></tr><tr><td><h3><i class="fa-flask" style="color:$info;">:flask:</i></h3></td><td><strong>Runnable lab</strong></td><td>Model-aware inference routing on Kind</td><td><a href="../../labs/the-ai-substrate/gaie-inference-routing.md">gaie-inference-routing.md</a></td></tr></tbody></table>
