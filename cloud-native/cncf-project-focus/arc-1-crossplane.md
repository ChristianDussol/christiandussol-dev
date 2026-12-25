---
description: >-
  Crossplane as a universal control plane: the four core components, a Terraform
  migration path, and why Compositions are the right platform abstraction.
---

# Episode 2: Crossplane

**One Kubernetes API. Any Cloud Provider.**

Crossplane is the most underrated CNCF project in the platform engineering space. This episode walks through the four core components, the migration path from Terraform and why Compositions are the right abstraction for a platform contract.

<figure><img src="../../.gitbook/assets/CNCF Project Focus #2 - Crossplane.png" alt="Episode 2 title card: Crossplane, one Kubernetes API for any cloud provider" width="563"><figcaption></figcaption></figure>

### 📎 Visual companion

[CNCF Project Focus #2: Crossplane carousel (PDF)](https://github.com/christian-dussol-cloud-native/crossplane/blob/main/carousel/CNCF%20Project%20Focus%20%232%20-%20Crossplane.pdf)

### What the episode covers

* Providers, Managed Resources, Composite Resources and Compositions
* The universal control plane as a platform engineering primitive
* A Terraform-to-Crossplane migration path for financial services
* Governance patterns: who owns what, and how Kyverno enforces it

<div><figure><img src="../../.gitbook/assets/Crossplane.png" alt="Crossplane sits between kubectl and four providers, AWS, Azure, Google Cloud and on-premises, all reached through one Kubernetes API" width="369"><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/Crossplane-4-components.png" alt="Crossplane&#x27;s four core components: a provider connects to a cloud platform and creates a managed resource, resources are bundled into a composition, and the composition is exposed to developers through an XRD as a simplified custom API" width="352"><figcaption></figcaption></figure></div>

### Read the deep-dive

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>From Terraform to Crossplane, in AWS in Plain English</td><td><a href="https://aws.plainenglish.io/from-terraform-to-crossplane-exploring-multi-cloud-infrastructure-management-7dd65f3a81c7">https://aws.plainenglish.io/from-terraform-to-crossplane-exploring-multi-cloud-infrastructure-management-7dd65f3a81c7</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>christian-dussol-cloud-native/crossplane</td><td><a href="https://github.com/christian-dussol-cloud-native/crossplane">https://github.com/christian-dussol-cloud-native/crossplane</a></td></tr><tr><td><h3><i class="fa-flask" style="color:$info;">:flask:</i></h3></td><td><strong>Runnable lab</strong></td><td>Control plane: one API across three clouds</td><td><a href="../../labs/infrastructure-foundations/crossplane-control-plane.md">crossplane-control-plane.md</a></td></tr></tbody></table>
