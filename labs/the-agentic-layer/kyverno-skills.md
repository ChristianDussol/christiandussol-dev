---
description: >-
  A policy generator, an eight-dimension auditor and a FinOps Skill that invokes
  both to test and validate its own output.
---

# Policy: three composable Skills for Kyverno governance

**What it shows.** A generator that turns natural language into a policy, its Chainsaw tests and its pass and block fixtures, always defaulting to Audit mode. An auditor that scores a policy across eight dimensions and calls the generator when tests are missing. And a FinOps Skill that queries live OpenCost data through MCP, generates tiered limits from actual usage, then invokes the other two to test and validate its own output.

The observable moment is a file shipped on purpose: `bad-policy.yaml`, generic LLM output, scores 1 out of 8. Run the auditor on it and watch it name the production issues hidden in YAML that looked correct: enforce by default, Deployment instead of Pod so autogen misses StatefulSet and CronJob, `"*"` instead of `"?*"`, no annotations, no tests.

A Skill does not make the model smarter. It makes it disciplined.

**What it needs.** Claude Code and Python. The full FinOps loop adds Minikube and OpenCost, with setup scripts included.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>kyverno/skills</td><td><a href="https://github.com/christian-dussol-cloud-native/kyverno/tree/main/skills">https://github.com/christian-dussol-cloud-native/kyverno/tree/main/skills</a></td></tr><tr><td><h3><i class="fa-file-lines" style="color:$info;">:file-lines:</i></h3></td><td><strong>The writing behind it</strong></td><td>From Prompts to Packages</td><td><a href="../../ai-native/skills-series/">skills-series</a></td></tr></tbody></table>

## What I learned

Composition works, and it is the part I would not have predicted. The FinOps Skill pulls real usage, generates limits, then calls the generator to produce tests and the auditor to score its own output. Three Skills validating each other with nobody orchestrating them by hand. That is closer to a system than to a set of prompts.

Encoding expertise turned out to be more durable than I expected. The generator is not a better prompt, it is a workflow with validation passes, official policy references and mandatory tests. Once written, it produces the same quality on a Tuesday afternoon as it did the day I built it, which is not true of me.

The same prompt across several tools produced YAML that looked correct and carried seven production issues. Enforce by default, so one apply can cause an outage. Matching Deployment rather than Pod, so autogen never covers StatefulSet, DaemonSet, Job or CronJob. `"*"` instead of `"?*"`, which allows the empty value the rule exists to forbid. And no test at all.

Every guard rail in these Skills exists because I hit the wall it prevents. That is the difference between encoding expertise and prompting for it: the discipline comes from what went wrong before, and a model cannot supply what it has not lived.
