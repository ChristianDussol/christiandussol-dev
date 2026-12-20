---
description: >-
  Reproducible labs behind the writing, from GPU allocation to governed MCP
  servers. Most run locally, no GPU and no cloud account required.
---

# Labs

The article is the explanation. The repository is the proof. This page is the proof.

Each lab exists to answer a question I could not answer by reading. They are not installation tutorials, and they are not demos of a happy path. Every one of them is built to make a specific mechanism observable: what the scheduler decides, what the policy refuses, what the audit trail records.

## In this section

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><h3><i class="fa-cubes" style="color:$primary;">:cubes:</i></h3></td><td><strong>Infrastructure foundations</strong></td><td>Serverless economics with Knative, a universal control plane with Crossplane, eBPF networking and PCI-DSS segmentation with Cilium.</td><td><a href="infrastructure-foundations.md">infrastructure-foundations.md</a></td></tr><tr><td><h3><i class="fa-eye" style="color:$primary;">:eye:</i></h3></td><td><strong>Observability</strong></td><td>Cost attribution with Prometheus, a unified telemetry pipeline with OpenTelemetry, and service mesh telemetry with Istio. The first two make the same point, that what you can observe is decided at admission. The third asks what is left when nobody enforced anything.</td><td><a href="observability.md">observability.md</a></td></tr><tr><td><h3><i class="fa-microchip" style="color:$primary;">:microchip:</i></h3></td><td><strong>The AI substrate</strong></td><td>GPU tier fallback with DRA, a CPU-only serving simulator with BLIS, and model-aware inference routing with GAIE. Simulated hardware, real scheduling and routing decisions.</td><td><a href="the-ai-substrate.md">the-ai-substrate.md</a></td></tr><tr><td><h3><i class="fa-robot" style="color:$primary;">:robot:</i></h3></td><td><strong>The agentic layer</strong></td><td>A governed MCP server exposing cost data under least privilege, and three composable Kyverno Skills.</td><td><a href="the-agentic-layer.md">the-agentic-layer.md</a></td></tr><tr><td><h3><i class="fa-gears" style="color:$primary;">:gears:</i></h3></td><td><strong>Kubernetes operations</strong></td><td>In-place pod resize, and the guardrails that have to exist before you enable it.</td><td><a href="kubernetes-operations.md">kubernetes-operations.md</a></td></tr></tbody></table>

## The argument that runs through all of them

Governance conditions measurement. Not the other way round.

The same pattern runs through most of these twelve labs, and it was not planned. Kyverno sits at admission, and without it the layer above produces nothing worth having. Metrics from pods with no limits are meaningless. Traces from services with no instrumentation annotation are absent. Costs with no allocation labels cannot be attributed. A resize with no ceiling is an unbounded write to your bill. A policy with no test is a guess in YAML.

That constraint is not a compliance overhead bolted on afterwards. It is what makes the data downstream mean anything.

Two labs take the opposite case, and that is why they earn their place. The service mesh lab asks what you can still observe when nobody enforced anything. The serving simulator has no admission layer at all, and its question is where simulation stops being evidence.

## Reproducible on purpose

The expensive parts of this stack are easy to write about and hard to verify. Most people reading about GPU allocation or inference routing do not have a GPU cluster to test the claim on, so they have to take the author's word for it.

Most of these labs remove that. Simulated GPUs, a vLLM simulator, synthetic cost data: the scheduling, the routing and the policy decisions are real even when the hardware is not. You are not asked to trust the write-up. You can watch the mechanism, break it, and disagree with me from evidence.

That constraint also shapes what they can teach. Without hardware they cannot demonstrate throughput. What they demonstrate is **behaviour**, which is the part that survives the next hardware generation anyway.

Where a lab needs a cloud account or a specific cluster version, it says so.

All of it is open source: code under Apache-2.0, documentation under CC BY-SA 4.0.
