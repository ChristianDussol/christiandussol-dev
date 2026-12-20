---
description: >-
  Four floors, one stack. How Kubernetes is becoming the substrate for AI:
  allocation, serving, routing, governance, and the token that prices all of it.
---

# Kubernetes as AI Substrate

A platform offers features you opt into. A substrate is the ground everything stands on, supporting without imposing.

Kubernetes is not adding AI features on the side. It is reshaping itself, one primitive at a time, into the thing the AI stack runs on natively. Accelerator allocation, distributed inference, intelligent routing, agent identity: capabilities that used to live in separate tools, pulled one by one into the control plane.

This series climbs that stack from the hardware up. Each piece explores one floor and points at the next. Together they trace a single move, repeated at every level: **Kubernetes shifting from counting to reasoning.**

I write it from a specific seat, a regulated financial-services end user, where deploying the model is the easy part and operating it under constraints is the real work. From that seat the same two questions return at every floor: _what does this cost, and how do I audit it._

The series is partial by design. The building is still going up.

### The series, bottom to top

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><h3><i class="fa-microchip" style="color:$primary;">:microchip:</i></h3></td><td><strong>1. Allocation: DRA</strong></td><td>For a decade Kubernetes counted accelerators. Counting cannot express preference, tier, or topology. DRA replaces the counter with a model.</td><td><a href="allocation-dra.md">allocation-dra.md</a></td></tr><tr><td><h3><i class="fa-server" style="color:$primary;">:server:</i></h3></td><td><strong>2. Serving: llm-d</strong></td><td>A GPU is not a served model. Prefill and decode share almost nothing, and running them on the same GPU wastes both.</td><td><a href="serving-llm-d.md">serving-llm-d.md</a></td></tr><tr><td><h3><i class="fa-route" style="color:$primary;">:route:</i></h3></td><td><strong>3. Routing: Gateway API Inference Extension</strong></td><td>Once a model is served across many pods, a request has to reach the right one. The instinct is a load balancer. For inference, that instinct is wrong.</td><td><a href="routing-gateway-api-inference-extension.md">routing-gateway-api-inference-extension.md</a></td></tr><tr><td><h3><i class="fa-scale-balanced" style="color:$primary;">:scale-balanced:</i></h3></td><td><strong>4. Governance: One Stack, Two Foundations</strong></td><td>The CNCF and the Agentic AI Foundation are shaping the agentic floor in parallel. They are not competing, and they are no longer separate movements.</td><td><a href="one-stack-two-foundations.md">one-stack-two-foundations.md</a></td></tr><tr><td><h3><i class="fa-coins" style="color:$primary;">:coins:</i></h3></td><td><strong>5. The Economic Layer: The Meter and the Machine</strong></td><td>The token became the atomic unit of AI value. But you cannot govern the cost of tokens if you do not understand the machine that produces them.</td><td><a href="the-meter-and-the-machine.md">the-meter-and-the-machine.md</a></td></tr><tr><td><h3><i class="fa-mountain" style="color:$primary;">:mountain:</i></h3></td><td><strong>6. The Shape I See</strong></td><td>The capstone. Standing still, pointing back down the slope, and naming the ridge above before the climb continues.</td><td><a href="the-shape-i-see.md">the-shape-i-see.md</a></td></tr></tbody></table>

***

**The builds behind these pieces:** [dynamic-resource-allocation](https://github.com/christian-dussol-ai-native/dynamic-resource-allocation) · [gateway-api-inference-extension](https://github.com/christian-dussol-ai-native/gateway-api-inference-extension)
