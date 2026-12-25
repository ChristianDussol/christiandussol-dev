---
description: >-
  One database definition provisioned on AWS, Azure or Google by changing a
  label, with the cost-centre policy sitting on the abstraction rather than on
  each provider.
---

# Control plane: one API across three clouds with Crossplane

**What it shows.** A database defined once, in business terms (size, engine, backup, cost centre), then provisioned on AWS RDS, Azure Database or Cloud SQL by changing a single label. No application code changes, no second tool.

The governance step is where it earns its place. The Kyverno policy sits on the abstraction, not on the provider: a DatabaseInstance without a cost-centre tag is refused whichever cloud it lands on. That is cost allocation enforced at the platform API rather than reconciled afterwards in three billing consoles.

**What it needs.** Minikube, plus a cloud account. The repo documents AWS Free Tier setup step by step.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>From Terraform to Crossplane, in AWS in Plain English</td><td><a href="https://aws.plainenglish.io/from-terraform-to-crossplane-exploring-multi-cloud-infrastructure-management-7dd65f3a81c7">https://aws.plainenglish.io/from-terraform-to-crossplane-exploring-multi-cloud-infrastructure-management-7dd65f3a81c7</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>crossplane-first-sample</td><td><a href="https://github.com/christian-dussol-cloud-native/crossplane/tree/main/crossplane-first-sample">https://github.com/christian-dussol-cloud-native/crossplane/tree/main/crossplane-first-sample</a></td></tr><tr><td><h3><i class="fa-file-lines" style="color:$info;">:file-lines:</i></h3></td><td><strong>The writing behind it</strong></td><td>Episode 2: Crossplane</td><td><a href="../../cloud-native/cncf-project-focus/arc-1-crossplane.md">arc-1-crossplane.md</a></td></tr></tbody></table>

## What I learned

The abstraction holds. A developer asks for a database in the vocabulary of the business, size and engine and backup and cost centre, and never learns what RDS calls a parameter group. That is the platform contract working as advertised, and it is rarer than the marketing suggests.

Because everything is a Kubernetes object, the whole estate inherits what Kubernetes already gives you: RBAC, audit logs, GitOps, drift correction. No second permission model, no second audit trail, no second tool to explain to a regulator.

Putting the policy on the abstraction rather than on each provider is what makes multi-cloud governance tractable. One rule covers three clouds, and the rule survives a provider change that would have invalidated three separate ones.

Switching cloud by changing a label looks like the demo trick. It is not: the composition behind it is where all the work lives, and the abstraction is only ever as good as that composition.

This is the one lab here that needs a cloud account. Vendor-neutral tooling does not mean vendor-free testing.
