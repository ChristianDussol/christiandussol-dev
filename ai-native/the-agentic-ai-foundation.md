---
description: >-
  Anthropic, OpenAI and Block put MCP, goose and AGENTS.md under the Linux
  Foundation. The CNCF playbook, applied to agentic AI.
---

# The Agentic AI Foundation

## Three competitors, one foundation, and a pattern we have seen before

In 2014, container orchestration was fragmented. Docker Swarm, Mesos, Diego, Kubernetes, all incompatible. Enterprises were paralysed by choice. Then the CNCF arrived in 2015 with neutral governance, and the rest is a decade of cloud-native history.

On December 9, 2025, the Linux Foundation announced the Agentic AI Foundation. Anthropic, OpenAI and Block, three direct competitors, co-founded it and donated their core projects to it. Backed by AWS, Google, Microsoft, Bloomberg and Cloudflare.

The playbook is not new. That is exactly why it is worth paying attention to.

### What the article covers

* **The three founding projects and what each solves.** MCP, the universal connector, donated by Anthropic with over ten thousand servers already published. goose, Block's local-first agent framework, effectively Minikube for AI agents. AGENTS.md, OpenAI's convention for predictable agent behavior, adopted by sixty thousand projects in four months
* **The "last mile" problem.** We have powerful models. We have Kubernetes and cloud platforms. What we lacked was the standardized connection layer between agents and enterprise systems. Without MCP, every integration is custom, multiplied by every agent you use
* **Why financial services care first.** Bloomberg is a Platinum member for a reason. You cannot connect agents to production systems without authentication, audit trails, data lineage, and compliance logging. MCP provides these as protocol features rather than custom add-ons
* **The foundation pattern, three times over.** Linux in the 2000s. Kubernetes in the 2010s. Agentic AI in the 2020s. Pre-competitive protocols create markets, which is why competitors cooperate at this layer
* **What it means for platform engineers.** MCP integration becomes expected rather than optional. Agent composition becomes practical, which is the microservices pattern applied to AI. Compliance frameworks can finally scale, because you approve the pattern once. And a new FinOps problem arrives, because agent-to-agent communication has a cost nobody is watching yet

### Read

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>The Agentic AI Foundation: Why 3 Competitors Just Changed the AI Landscape</td><td><a href="https://medium.com/@christian.dussol/the-agentic-ai-foundation-why-3-competitors-just-changed-the-ai-landscape-b7f762bdc238">https://medium.com/@christian.dussol/the-agentic-ai-foundation-why-3-competitors-just-changed-the-ai-landscape-b7f762bdc238</a></td></tr><tr><td><picture><source srcset="../.gitbook/assets/aaif-symbol-white-32.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/aaif-symbol-black-32.svg" alt="AAIF" data-size="line"></picture></td><td><strong>The announcement</strong></td><td>Linux Foundation Announces the Formation of the Agentic AI Foundation, 9 December 2025</td><td><a href="https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation">https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation</a></td></tr><tr><td><h3><i class="fa-chart-line" style="color:$primary;">:chart-line:</i></h3></td><td><strong>The projects, as they stand</strong></td><td>The foundation's collection on LFX Insights</td><td><a href="https://insights.linuxfoundation.org/collection/agentic-ai-foundation">https://insights.linuxfoundation.org/collection/agentic-ai-foundation</a></td></tr><tr><td><picture><source srcset="../.gitbook/assets/aaif-symbol-white-32.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/aaif-symbol-black-32.svg" alt="AAIF" data-size="line"></picture></td><td><strong>AAIF Project Focus</strong></td><td>Project by project on this site</td><td><a href="aaif-project-focus/">aaif-project-focus</a></td></tr></tbody></table>
