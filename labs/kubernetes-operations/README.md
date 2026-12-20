---
description: >-
  Vertical scaling without the restart, and the guardrails that have to exist
  before the feature is safe to enable.
---

# Kubernetes operations

Operational primitives where the feature is simple and the governance is the content.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><img src="../../.gitbook/assets/kubernetes-icon-32.svg" alt="Kubernetes" data-size="line"></td><td><strong>Resize: vertical scaling without the restart</strong></td><td>0.5 to 1.5 and back down to 0.3 with the restart counter at zero, and the guardrails that refuse a resize that would have gone too far.</td><td><a href="in-place-pod-resize.md">in-place-pod-resize.md</a></td></tr></tbody></table>
