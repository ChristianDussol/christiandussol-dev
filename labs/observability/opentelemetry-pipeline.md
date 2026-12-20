---
description: >-
  An OTel Collector gateway, zero-code auto-instrumentation across three
  services, and sampling presented as a cost decision rather than a
  configuration option.
---

# Traces: a unified telemetry pipeline with OpenTelemetry

**What it shows.** An OTel Collector gateway, zero-code auto-instrumentation, and a three-service demo (Order, Payment, Inventory) whose calls you follow end to end in Jaeger. Traces, metrics and logs leave through one pipeline instead of three agents.

Two parts earn their keep. Head and tail sampling, presented as a cost decision rather than a config option: you choose how much telemetry is worth keeping. And the same governance loop as the metrics lab, applied to instrumentation. Without enforcement, a service ships without OTel annotations and its failures are simply invisible.

**What it needs.** Minikube, 4 CPU and 8 GB. Nothing else.

→ [opentelemetry-first-sample](https://github.com/christian-dussol-cloud-native/opentelemetry/tree/main/opentelemetry-first-sample)

📄 The writing behind it: [Episode 5: OpenTelemetry](../../cloud-native/cncf-project-focus/arc-2-opentelemetry.md)

## What I learned

Zero-code instrumentation genuinely works, and that still surprises me. An annotation on a pod, no import, no library, no redeployment of a code change, and the traces appear. For an estate where touching legacy services is a change-request conversation, that is the difference between observability you plan for and observability you can actually get.

The Collector as a single egress point is worth more than the vendor neutrality it is usually sold on. One place where telemetry leaves the cluster is one place to filter PII, one place to enforce retention, one place an auditor asks about. Three agents would have meant three of each.

Sampling is a cost decision before it is a configuration option. Head versus tail is really a question about how much telemetry is worth paying to keep, and framing it as a config choice hides the decision from the people who should be making it.

An uninstrumented service does not fail loudly, it fails invisibly. That asymmetry is why the annotation belongs at admission rather than in a team's checklist: nobody notices the traces that were never emitted.
