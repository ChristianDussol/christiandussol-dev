---
description: >-
  Kubernetes operations from production: command workflows organized by role,
  resource governance, and in-place pod resize with the guardrails it needs.
---

# Kubernetes

The substrate under everything else on this site. These are the parts I had to learn twice.

Each topic below started the same way: something broke, or something was slower than it should have been, and the official documentation explained the mechanism without explaining the choice. What follows is the version I wish had existed at the time.

### In this section

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><h3><i class="fa-terminal" style="color:$primary;">:terminal:</i></h3></td><td><strong>Command reference</strong></td><td>Organizing kubectl by role rather than alphabetically. Developer, administrator, security, troubleshooting, monitoring. Speed in Kubernetes is not about knowing every command, it is about having the right ones at hand for the moment you are in.</td><td><a href="command-reference.md">command-reference.md</a></td></tr><tr><td><h3><i class="fa-sliders" style="color:$primary;">:sliders:</i></h3></td><td><strong>Resource management</strong></td><td>Pod resources, LimitRange, ResourceQuota, and Kyverno. Four layers that decide whether your pod gets scheduled, throttled, or killed. Most of the confusion around <em>"exceeded quota"</em> errors comes from not knowing which layer rejected you.</td><td><a href="resource-management.md">resource-management.md</a></td></tr><tr><td><h3><i class="fa-arrows-up-down" style="color:$primary;">:arrows-up-down:</i></h3></td><td><strong>Vertical scaling without the restart</strong></td><td>Changing CPU and memory on a running container without a restart. A genuinely useful capability, and one that needs governance before it goes anywhere near production.</td><td><a href="vertical-scaling-without-the-restart.md">vertical-scaling-without-the-restart.md</a></td></tr></tbody></table>
