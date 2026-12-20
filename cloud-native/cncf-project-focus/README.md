---
description: >-
  Hands-on CNCF deep-dives organized by thematic arc: infrastructure,
  observability, Cloud Native AI infrastructure, inference and platform. Working
  labs and governance.
---

# CNCF Project Focus

A series exploring CNCF graduated and incubating projects through hands-on labs, production deployments, and Kyverno governance policies.

Each episode pairs a carousel with hands-on labs, my own or the project's official ones, and a Medium deep-dive when there is more to say. The series tries to show how these projects compose, episode by episode, into something that hangs together.

{% hint style="info" %}
📚 **Series hub on GitHub:** A central index maintained alongside this site, tracking every episode, every arc and every supporting artifact: [CNCF Project Focus Series](https://github.com/christian-dussol-cloud-native/cloud-native-knowledge-hub/blob/main/CNCF-Project-Focus-Series.md)
{% endhint %}

The series is organized into five arcs, following the floors of the substrate map from the bottom up.

## Arc 1: Infrastructure Foundations

**Status: complete**

The plumbing layer. How do you compose serverless, infrastructure provisioning, and networking into a platform that scales beyond a single cloud and a single team?

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><img src="../../.gitbook/assets/knative-icon-32.svg" alt="Knative" data-size="line"></td><td><strong>Episode 1: Knative</strong></td><td>Vendor-neutral serverless on Kubernetes</td><td><a href="arc-1-knative.md">arc-1-knative.md</a></td></tr><tr><td><img src="../../.gitbook/assets/crossplane-icon-32.svg" alt="Crossplane" data-size="line"></td><td><strong>Episode 2: Crossplane</strong></td><td>One Kubernetes API, any cloud provider</td><td><a href="arc-1-crossplane.md">arc-1-crossplane.md</a></td></tr><tr><td><img src="../../.gitbook/assets/cilium-icon-32.svg" alt="Cilium" data-size="line"></td><td><strong>Episode 3: Cilium</strong></td><td>Kernel-native Kubernetes networking</td><td><a href="arc-1-cilium.md">arc-1-cilium.md</a></td></tr></tbody></table>

## Arc 2: Observability

**Status: complete**

You cannot optimize what you cannot see. From metrics collection to distributed tracing to service mesh, the observability layer is what turns a platform from operable to ownable. Measure, trace, control.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><img src="../../.gitbook/assets/prometheus-icon-32.svg" alt="Prometheus" data-size="line"></td><td><strong>Episode 4: Prometheus</strong></td><td>Cloud-native metrics with FinOps-grade governance</td><td><a href="arc-2-prometheus.md">arc-2-prometheus.md</a></td></tr><tr><td><img src="../../.gitbook/assets/opentelemetry-icon-32.svg" alt="OpenTelemetry" data-size="line"></td><td><strong>Episode 5: OpenTelemetry</strong></td><td>The unified observability pipeline</td><td><a href="arc-2-opentelemetry.md">arc-2-opentelemetry.md</a></td></tr><tr><td><img src="../../.gitbook/assets/istio-icon-32-v2.svg" alt="Istio" data-size="line"></td><td><strong>Episode 6: Istio</strong></td><td>Service mesh, ambient mode and zero-trust networking</td><td><a href="arc-2-istio.md">arc-2-istio.md</a></td></tr></tbody></table>

## Arc 3: Cloud Native AI Infrastructure

**Status: complete**

Three questions behind running an AI workload on Kubernetes, one per episode: how do workloads share a GPU, how do they get their data, and when is a workload admitted? Each episode has to show one primitive that Kubernetes absorbs, otherwise it does not belong in the arc.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><img src="../../.gitbook/assets/hami-icon-32.svg" alt="HAMi" data-size="line"></td><td><strong>Episode 7: HAMi</strong></td><td>Heterogeneous GPU sharing on Kubernetes</td><td><a href="arc-3-hami.md">arc-3-hami.md</a></td></tr><tr><td><img src="../../.gitbook/assets/fluid-icon-32.svg" alt="Fluid" data-size="line"></td><td><strong>Episode 8: Fluid</strong></td><td>Dataset orchestration and caching on Kubernetes</td><td><a href="arc-3-fluid.md">arc-3-fluid.md</a></td></tr><tr><td><img src="../../.gitbook/assets/kueue-icon-32.svg" alt="Kueue" data-size="line"> <img src="../../.gitbook/assets/volcano-icon-32.svg" alt="Volcano" data-size="line"></td><td><strong>Episode 9: Kueue and Volcano</strong></td><td>Batch admission and gang scheduling, closing the arc</td><td><a href="arc-3-kueue-volcano.md">arc-3-kueue-volcano.md</a></td></tr></tbody></table>

The three compose into one chain: what the workload runs on, how it is fed, and who is allowed in. It is also where the CNCF draws its own line, with the AI Inference and Agentic track at KubeCon separating scheduling and accelerator utilization from model serving and routing.

## Arc 4: Cloud Native AI Inference

**Status: next**

The Serving and Routing floors. A classic load balancer treats an LLM request as stateless and uniform, and it is neither: cost varies with prompt and output length, and every model server keeps its KV cache. The arc follows one request, gateway to prefill and decode pods, and asks what a useful token costs at a given time to first token and time per output token.

* Episode 10, llm-d (serving): how do you distribute inference?
* Episode 11, llm-d (routing): how do you route an inference request?
* Episode 12, KServe: how do you operate model serving at platform scale?

vLLM (PyTorch Foundation), the Gateway API Inference Extension (a Kubernetes subproject) and agentgateway (AAIF) run across the arc without an episode of their own.

## Arc 5: Cloud Native AI Platform

**Status: planned**

Above inference, the platform floor splits in two.

* Agent platform: kagent, then Agent Substrate.
* ML platform: Kubeflow, where the map opens onto training.

Numbered when the arc starts.
