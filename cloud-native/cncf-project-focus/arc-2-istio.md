---
description: >-
  Istio in ambient mode: ztunnel and waypoints, zero trust in eight lines,
  traffic through the Gateway API, and whether you need a service mesh at all.
---

# Episode 6: Istio

**Service mesh for Kubernetes.**

Arc 2 asked three questions in order. Prometheus measures. OpenTelemetry traces. **Istio controls.**

Look at a single service-to-service call and five questions appear at once. Is it encrypted. Is the caller authorized. What is the latency, what are the errors, where is the telemetry. At fifty services the arithmetic turns hostile: up to 2,450 possible call paths, and every team rebuilding retries, timeouts and TLS its own way.

A service mesh moves that layer out of the application. **The app keeps business logic. The mesh handles security, traffic and telemetry.**

<figure><img src="../../.gitbook/assets/1 (12).png" alt="Episode 6 title card: Istio, service mesh for Kubernetes"><figcaption></figcaption></figure>

### 📎 Visual companion

[CNCF Project Focus #6: Istio carousel (PDF)](https://github.com/christian-dussol-cloud-native/istio/blob/main/carousel/CNCF%20Project%20Focus%20%236%20-%20Istio.pdf)

### What the episode covers

* **What Istio is, and the eight years behind it.** Born in 2017 at Google and IBM on top of Envoy, ambient mesh introduced in 2022, CNCF Graduated in July 2023, ambient mode GA in 1.24
* **The architecture in one sentence.** You declare, istiod distributes, the proxies enforce. Config through xDS, identity through a built-in CA
* **Zero trust in eight lines.** A mesh-wide `PeerAuthentication` in STRICT mode, and plaintext stops being accepted anywhere. Then an `AuthorizationPolicy` so that only service A may call service B, by workload identity rather than by IP
* **Traffic through the Gateway API.** A 90/10 split to a v2 and a two-second request timeout, expressed in an `HTTPRoute` rather than in a vendor CRD
* **Observability for free.** `istio_requests_total` gives you 5xx by caller on a service you never instrumented. Latency, traffic and errors, three of the four golden signals, the same way for every service whoever wrote it
* **Ambient mode, and why it changes the trade-off.** No sidecars: one ztunnel per node handling L4 and mTLS, with an optional waypoint for L7. **L4 everywhere, L7 only where you need it**
* **And whether you need one at all.** A mesh is infrastructure you operate. The article says plainly when it is not worth it: a few services in one repository, no platform team to run it, or nothing to take out of the services in the first place

<div><figure><img src="../../.gitbook/assets/7.png" alt="The Istio architecture in sidecar mode: the istiod control plane distributes configuration over xDS and identities from its certificate authority to an Envoy proxy running beside each application, with mTLS between every proxy" width="375"><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/12.png" alt="Istio in ambient mode: no sidecars, one ztunnel per node handling layer 4 with an HBONE mTLS tunnel between nodes, and an optional waypoint proxy for layer 7, enabled on a namespace with two commands" width="375"><figcaption></figcaption></figure></div>

### Read the deep-dive

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Understanding Istio: a hands-on introduction to the service mesh</td><td><a href="https://medium.com/@christian.dussol/understanding-istio-a-hands-on-introduction-to-the-service-mesh-04b162b83480">https://medium.com/@christian.dussol/understanding-istio-a-hands-on-introduction-to-the-service-mesh-04b162b83480</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>christian-dussol-cloud-native/istio</td><td><a href="https://github.com/christian-dussol-cloud-native/istio">https://github.com/christian-dussol-cloud-native/istio</a></td></tr><tr><td><h3><i class="fa-flask" style="color:$info;">:flask:</i></h3></td><td><strong>Runnable lab</strong></td><td>Service mesh telemetry with Istio</td><td><a href="../../labs/observability/istio-ambient-telemetry.md">istio-ambient-telemetry.md</a></td></tr></tbody></table>

The lab runs on a laptop in about 45 minutes, on kind with Istio in ambient mode, every step mapped onto a carousel slide. The most instructive of them is the one where a correct policy breaks the moment a waypoint enters the path.
