---
description: >-
  The Collector architecture, auto-instrumentation in a mixed Java and Python
  estate, and correlating traces with metrics and logs without vendor lock-in.
---

# Episode 5: OpenTelemetry

**The Unified Observability Pipeline.**

OpenTelemetry is the vendor-neutral bet that won. This episode covers the Collector architecture, the reality of auto-instrumentation in a mixed Java/Python estate and how traces and metrics finally talk to each other when the pipeline is right.

<figure><img src="../../.gitbook/assets/1 (2).png" alt="Episode 5 title card: OpenTelemetry, vendor-neutral unified observability" width="563"><figcaption></figcaption></figure>

### 📎 Visual companion

[CNCF Project Focus #5: OpenTelemetry carousel (PDF)](https://github.com/christian-dussol-cloud-native/opentelemetry/blob/main/carousel/CNCF%20Project%20Focus%20%235%20-%20OpenTelemetry.pdf)

### What the episode covers

* OpenTelemetry Collector: receivers, processors, exporters
* Auto-instrumentation in a regulated environment
* Correlating traces with metrics and logs without lock-in
* The migration path from Jaeger-only tracing to full OTel

<figure><img src="../../.gitbook/assets/9.png" alt="The OpenTelemetry architecture: instrumented microservices and infrastructure send OTLP to the Collector, which receives, processes and exports to Jaeger, Prometheus, Loki and Grafana, with the API, the SDK, OTLP and the Collector as the four core components"><figcaption></figcaption></figure>

### Read the deep-dive

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>OpenTelemetry: vendor-neutral unified observability for cloud native</td><td><a href="https://medium.com/@christian.dussol/opentelemetry-vendor-neutral-unified-observability-for-cloud-native-d8fccf4475e9">https://medium.com/@christian.dussol/opentelemetry-vendor-neutral-unified-observability-for-cloud-native-d8fccf4475e9</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>christian-dussol-cloud-native/opentelemetry</td><td><a href="https://github.com/christian-dussol-cloud-native/opentelemetry">https://github.com/christian-dussol-cloud-native/opentelemetry</a></td></tr><tr><td><h3><i class="fa-flask" style="color:$info;">:flask:</i></h3></td><td><strong>Runnable lab</strong></td><td>Traces: a unified telemetry pipeline</td><td><a href="../../labs/observability/opentelemetry-pipeline.md">opentelemetry-pipeline.md</a></td></tr></tbody></table>
