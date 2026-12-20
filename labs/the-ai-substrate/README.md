---
description: >-
  GPU tier fallback with DRA, inference simulated on CPU, and model-aware
  routing with GAIE. Three labs on a laptop: simulated hardware, real decisions.
---

# The AI substrate

Three floors of the AI substrate, made observable without hardware. The accelerators are simulated, the model server is a stand-in and the cluster is a discrete-event model, but the scheduling, routing and queueing decisions are real. That is the line these labs are careful to draw.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><img src="../../.gitbook/assets/kubernetes-icon-32.svg" alt="Kubernetes" data-size="line"></td><td><strong>Allocation: walking the Prioritized List cascade with DRA</strong></td><td>H100 gone, the pod lands on A100; A100 gone, it lands on L4. Kind, 4 GB and thirty minutes, no GPU and no cloud.</td><td><a href="dra-prioritized-list.md">dra-prioritized-list.md</a></td></tr><tr><td><h3><i class="fa-gauge-high" style="color:$primary;">:gauge-high:</i></h3></td><td><strong>Serving: what a simulator lets you learn without a GPU</strong></td><td>One question answered with commands you can run, and a stated calibration scope of 7 to 9% median error outside which fidelity is unknown.</td><td><a href="blis-serving-simulator.md">blis-serving-simulator.md</a></td></tr><tr><td><h3><i class="fa-route" style="color:$primary;">:route:</i></h3></td><td><strong>Routing: model-aware inference routing with GAIE and agentgateway</strong></td><td>The x-inference-pod header names the pod the Endpoint Picker chose, so the routing decision becomes something you can point at.</td><td><a href="gaie-inference-routing.md">gaie-inference-routing.md</a></td></tr></tbody></table>
