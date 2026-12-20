---
description: >-
  Metrics, traces and mesh telemetry. Three labs on what makes observability
  data usable, and on what you can still observe when nobody enforced anything.
---

# Observability

The second arc, and the place where the argument of this whole section is clearest. The quality of what you observe is decided before any collector runs: at admission for the first two labs, and at the proxy for the third.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><img src="../../.gitbook/assets/prometheus-icon-32.svg" alt="Prometheus" data-size="line"></td><td><strong>Metrics: cost attribution with Prometheus and Kyverno</strong></td><td>PromQL for cost per team and waste per namespace, shipped with a deliberately over-provisioned workload so the waste queries have something real to find.</td><td><a href="prometheus-cost-attribution.md">prometheus-cost-attribution.md</a></td></tr><tr><td><img src="../../.gitbook/assets/opentelemetry-icon-32.svg" alt="OpenTelemetry" data-size="line"></td><td><strong>Traces: a unified telemetry pipeline with OpenTelemetry</strong></td><td>Traces, metrics and logs leave through one pipeline instead of three agents, followed end to end in Jaeger across three services.</td><td><a href="opentelemetry-pipeline.md">opentelemetry-pipeline.md</a></td></tr><tr><td><img src="../../.gitbook/assets/istio-icon-32-v2.svg" alt="Istio" data-size="line"></td><td><strong>Service mesh telemetry with Istio: metrics for code you don't own</strong></td><td>A waypoint proxy yields an availability SLI and a p99 latency SLI for a service with no OpenTelemetry SDK, without touching a line of it.</td><td><a href="istio-ambient-telemetry.md">istio-ambient-telemetry.md</a></td></tr></tbody></table>
