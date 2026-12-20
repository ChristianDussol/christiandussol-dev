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

→ [crossplane-first-sample](https://github.com/christian-dussol-cloud-native/crossplane/tree/main/crossplane-first-sample)

📄 The writing behind it: [Episode 2: Crossplane](../../cloud-native/cncf-project-focus/arc-1-crossplane.md)

## What I learned

The abstraction holds. A developer asks for a database in the vocabulary of the business, size and engine and backup and cost centre, and never learns what RDS calls a parameter group. That is the platform contract working as advertised, and it is rarer than the marketing suggests.

Because everything is a Kubernetes object, the whole estate inherits what Kubernetes already gives you: RBAC, audit logs, GitOps, drift correction. No second permission model, no second audit trail, no second tool to explain to a regulator.

Putting the policy on the abstraction rather than on each provider is what makes multi-cloud governance tractable. One rule covers three clouds, and the rule survives a provider change that would have invalidated three separate ones.

Switching cloud by changing a label looks like the demo trick. It is not: the composition behind it is where all the work lives, and the abstraction is only ever as good as that composition.

This is the one lab here that needs a cloud account. Vendor-neutral tooling does not mean vendor-free testing.
