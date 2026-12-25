---
description: >-
  Prometheus as the metrics substrate rather than a monitoring tool. PromQL
  patterns for cost attribution, kube-prometheus-stack, and Kyverno label
  hygiene.
---

# Episode 4: Prometheus

**Cloud-Native Metrics with FinOps-Grade Governance.**

The first episode of Arc 2 treats Prometheus not as a monitoring tool but as the metrics substrate of the entire observability stack. PromQL for FinOps, kube-prometheus-stack as a reference deployment and the governance layer that turns raw metrics into actionable cost data.

<figure><img src="../../.gitbook/assets/1 (1).png" alt="Episode 4 title card: Prometheus, cloud-native metrics and monitoring" width="563"><figcaption></figcaption></figure>

### 📎 Visual companion

[CNCF Project Focus #4: Prometheus carousel (PDF)](https://github.com/christian-dussol-cloud-native/prometheus/blob/main/carousel/CNCF%20Project%20Focus%20%234%20-%20Prometheus.pdf)

### What the episode covers

* kube-prometheus-stack deployment patterns
* PromQL patterns for cost attribution and right-sizing
* Kyverno policies for metric hygiene and label enforcement
* The Grafana dashboards I actually use in production

<figure><img src="../../.gitbook/assets/5.png" alt="From metrics to decisions: Prometheus discovers pods, namespaces, labels and nodes in the cluster, scrapes and stores them in its time-series database, takes batch jobs through the Pushgateway, then feeds Alertmanager for Slack and email and Grafana for per-team dashboards, cost attribution and utilisation views"><figcaption></figcaption></figure>

### Read the deep-dive

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Prometheus: not just monitoring, the foundation of every cost decision you'll make</td><td><a href="https://medium.com/@christian.dussol/prometheus-not-just-monitoring-the-foundation-of-every-cost-decision-youll-make-50ae3c2c0beb">https://medium.com/@christian.dussol/prometheus-not-just-monitoring-the-foundation-of-every-cost-decision-youll-make-50ae3c2c0beb</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>christian-dussol-cloud-native/prometheus</td><td><a href="https://github.com/christian-dussol-cloud-native/prometheus">https://github.com/christian-dussol-cloud-native/prometheus</a></td></tr><tr><td><h3><i class="fa-flask" style="color:$info;">:flask:</i></h3></td><td><strong>Runnable lab</strong></td><td>Metrics: cost attribution with Prometheus and Kyverno</td><td><a href="../../labs/observability/prometheus-cost-attribution.md">prometheus-cost-attribution.md</a></td></tr></tbody></table>
