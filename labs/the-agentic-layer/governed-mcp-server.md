---
description: >-
  Kubernetes cost data exposed to an agent under three constraints that live in
  code: read-only by construction, one audit line per call, and a budget guard.
---

# Governance: a governed MCP server

**What it shows.** Connecting an agent to sensitive data is easy. The interesting part is the boundary: who may the agent ask, what may it do, how many times, and where is the proof of what happened. This server exposes Kubernetes cost data from OpenCost to an agent under three constraints that live in code rather than in a prompt: read-only by construction, one audit line per call, and a budget guard.

Least privilege appears twice, in two different places, and that is deliberate. It is **declared** in the protocol metadata, through MCP annotations a host reads before ever calling the tool, and **enforced** in the policy module at call time. Without the annotations, MCP's defaults advertise the opposite. And the architecture itself is checked rather than described: one of the thirty tests fails if the business logic ever imports the protocol or the governance layer.

Its most useful feature is a deliberate limitation. The budget guard counts in memory, so it cannot see other instances. That is not a bug, and the section below explains why it became more interesting than the parts that work.

**What it needs.** Python. Runs fully offline in synthetic mode, with fictional data. No cluster required. Point it at a real OpenCost when you have one.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Connecting an agent is the easy part: what building a governed MCP server taught me</td><td><a href="https://medium.com/@christian.dussol/connecting-an-agent-is-the-easy-part-what-building-a-governed-mcp-server-taught-me-d333f1e82365">https://medium.com/@christian.dussol/connecting-an-agent-is-the-easy-part-what-building-a-governed-mcp-server-taught-me-d333f1e82365</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>model-context-protocol</td><td><a href="https://github.com/christian-dussol-ai-native/model-context-protocol">https://github.com/christian-dussol-ai-native/model-context-protocol</a></td></tr><tr><td><h3><i class="fa-file-lines" style="color:$info;">:file-lines:</i></h3></td><td><strong>The writing behind it</strong></td><td>Episode 1: MCP</td><td><a href="../../ai-native/aaif-project-focus/episode-1-mcp.md">episode-1-mcp.md</a></td></tr></tbody></table>

## What I learned

The protocol carries less than I expected, and that turns out to be the good news. MCP standardises how a tool is described and called, and deliberately leaves policy, identity and audit to the surrounding system. That is what makes it composable: the governance I needed was mine to write, not something I had to fight the protocol to add.

The synthetic mode changed who can run this. A governed server that needs a live cluster and a cost backend is a demo three people will try. One that runs offline with fictional data is something a reader can have working in five minutes, and the governance is identical either way.

Read-only by construction beats read-only by instruction. A boundary that lives in the code survives a prompt that does not, and the difference matters most on the day someone finds a way to phrase the request differently.

Keeping governance behind a swappable interface mattered more than the implementation behind it. Today the rules are Python. Tomorrow a Kyverno or OPA engine could replace them without touching the service or the protocol layer. The policy engine is an implementation detail; the fact that a decision happens before the data is read is not.

{% hint style="warning" icon="circle-minus" %}
And the limitation taught me the most. The budget counter is process-local, so behind a load balancer with several instances the effective limit becomes a multiple of the configured one. Before the July 2026 stateless revision, a remote server could lean on sticky sessions, so a client kept returning to the same instance and the per-process counter held together by accident. With any request now free to reach any instance, that counter stops being a footnote and becomes a visible gap. **The revision did not create the limitation and does not fix it. It removed what used to mask it.**
{% endhint %}
