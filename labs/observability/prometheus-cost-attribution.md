---
description: >-
  PromQL query sets for cost attribution, waste detection and SLO tracking, with
  Kyverno enforcing at admission the labels that make the metrics mean anything.
---

# Metrics: cost attribution with Prometheus and Kyverno

**What it shows.** The kube-prometheus-stack with PromQL query sets for cost attribution, waste detection, capacity forecasting and SLO tracking, plus two Grafana dashboards. A deliberately over-provisioned workload ships with it, so the waste queries have something real to find.

The argument sits in the loop. Kyverno enforces resource limits and cost labels at admission, which is what makes the metrics mean anything: a pod without limits produces utilisation data you cannot act on. Governance first, then measurement, then dashboards that feed the next policy review.

**What it needs.** A local cluster (Minikube, kind or k3d), 4 CPU and 8 GB. Nothing else.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Prometheus: not just monitoring, the foundation of every cost decision you'll make</td><td><a href="https://medium.com/@christian.dussol/prometheus-not-just-monitoring-the-foundation-of-every-cost-decision-youll-make-50ae3c2c0beb">https://medium.com/@christian.dussol/prometheus-not-just-monitoring-the-foundation-of-every-cost-decision-youll-make-50ae3c2c0beb</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>prometheus-first-sample</td><td><a href="https://github.com/christian-dussol-cloud-native/prometheus/tree/main/prometheus-first-sample">https://github.com/christian-dussol-cloud-native/prometheus/tree/main/prometheus-first-sample</a></td></tr><tr><td><h3><i class="fa-file-lines" style="color:$info;">:file-lines:</i></h3></td><td><strong>The writing behind it</strong></td><td>Episode 4: Prometheus</td><td><a href="../../cloud-native/cncf-project-focus/arc-2-prometheus.md">arc-2-prometheus.md</a></td></tr></tbody></table>

## What I learned

The PromQL queries turned out to be the durable artefact. Once a query expresses cost per team or waste per namespace correctly, it keeps working across clusters and across years, because the metric names are a stable contract. That is a rare property in this ecosystem, and it is why the query files outlived the dashboards I built on top of them.

Once the labels are enforced, PromQL stops being a monitoring language and becomes a finance one. The same expression that shows CPU utilisation shows spend per cost centre, with no additional tooling. The FinOps capability was already in the cluster, waiting for the label hygiene to make it usable.

Metrics from pods without limits are not merely incomplete, they are misleading. Utilisation measured against no ceiling is a number with no denominator, and a dashboard full of them looks informative while telling you nothing.

Shipping a deliberately over-provisioned workload was the right call. A waste-detection query with nothing to detect teaches nobody anything.
