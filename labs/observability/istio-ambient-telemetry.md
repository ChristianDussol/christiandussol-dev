---
description: >-
  Istio in ambient mode, and two golden signals read off a service that ships
  with no instrumentation code at all.
---

# Service mesh telemetry with Istio: metrics for code you don't own

**What it shows.** Istio in ambient mode on a kind cluster, no sidecars, one ztunnel per node. The lab runs end to end, from mTLS and identity-based authorization to a weighted traffic split, but the step that earns its place here is the last one.

A service called `legacy-pricing` ships with no OpenTelemetry SDK and no metrics code at all. A waypoint proxy sits in its path and sees every request. From that alone you get `istio_requests_total` by caller and response code, then the two golden signals that matter most: an availability SLI and a p99 latency SLI, **without touching a line of the service**. The lab shows them being read in Prometheus against traffic that fails on purpose.

The previous two labs make observability possible by enforcing it at admission. This one asks what you can still observe when nobody enforced anything, and the answer turns out to be most of what you need for an SLO.

**What it needs.** kind, kubectl, istioctl and the Prometheus addon that ships with Istio. No cloud account.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Understanding Istio: a hands-on introduction to the service mesh</td><td><a href="https://medium.com/@christian.dussol/understanding-istio-a-hands-on-introduction-to-the-service-mesh-04b162b83480">https://medium.com/@christian.dussol/understanding-istio-a-hands-on-introduction-to-the-service-mesh-04b162b83480</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>istio-ambient-lab</td><td><a href="https://github.com/christian-dussol-cloud-native/istio/tree/main/istio-ambient-lab">https://github.com/christian-dussol-cloud-native/istio/tree/main/istio-ambient-lab</a></td></tr><tr><td><h3><i class="fa-file-lines" style="color:$info;">:file-lines:</i></h3></td><td><strong>The writing behind it</strong></td><td>Episode 6: Istio</td><td><a href="../../cloud-native/cncf-project-focus/arc-2-istio.md">arc-2-istio.md</a></td></tr></tbody></table>

## What I learned

A waypoint moves the enforcement point, and step 6 of the lab is the most instructive failure in it. An identity policy that is correct in sidecar mode, and correct in ambient mode without a waypoint, breaks the moment a waypoint enters the path, because the destination ztunnel then sees the waypoint's identity rather than the caller's. The policy did not become wrong. The topology moved underneath it.

Two layers means two failure modes, and the error tells you which one refused you. A denial by ztunnel drops the connection. A denial by the waypoint returns an HTTP 403.

The metrics carry a label most dashboards get wrong. In ambient mode L7 metrics come from the waypoint, so they arrive with `reporter="waypoint"`. Every query and dashboard written for sidecars filters on `source` or `destination` and silently misses this traffic. An open Istio issue tracks fixing the shipped dashboards, which tells you how easy this is to walk into.

And the honest part, which cost me time: the first Prometheus query comes back empty, then returns zero, before it returns anything real. Empty means the waypoint has not been scraped yet; zero means it has been scraped once and `rate()` still needs a second sample. Neither means the lab failed. Documenting that is worth more than a screenshot of the result.
