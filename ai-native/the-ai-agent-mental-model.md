---
description: >-
  A four-layer framework for the AI agent ecosystem. Foundation, capabilities,
  integration, expertise, and where MCP and Skills actually sit.
---

# The AI Agent Mental Model

## Four layers, and everything clicks

MCP, Agent Skills, AAIF, AGENTS.md. Everyone is talking about AI agents and almost nobody explains how the pieces fit together.

This is the framework I built after a few months in the ecosystem, and it is the one that made the confusion resolve. Four layers, each building on the one below it.

### The four layers

**Layer 1: Foundation.** What makes AI _agentic_. Traditional AI answers. Agentic AI plans, uses tools, acts, and iterates. The difference is autonomy.

**Layer 2: Capabilities.** What agents can _do_. Read data, execute code, create artifacts, search. Tools are the agent's hands and eyes. Without them there is only conversation.

**Layer 3: Integration.** How agents _connect_. MCP is USB for AI agents: write the integration once, and any MCP-compatible agent can use it. Before the standard, you rebuilt the same tool for Claude, then for Cursor, then for ChatGPT.

**Layer 4: Expertise.** How agents _learn_. Tools tell an agent what is available. Skills tell it how to use them well. You can hand someone a toolbox and a manual for the toolbox, and still not have a carpenter.

### Why this page exists

The layers are not academic. Layer 4 is where my series From Prompts to Packages lives, and that series does not fully make sense without this framing. The Skills work is Layer 4 built on Layer 3, on top of the governance described in The Agentic AI Foundation.

The article also works the framework through a single concrete case, a Kubernetes FinOps agent, and shows what changes at each layer. Without Layer 4, the agent tells you to reduce replicas. With it, the agent applies the FinOps methodology: inform, optimize, operate, iterate.

### Read

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Lost in the AI Agent Ecosystem? Here's Your Mental Model</td><td><a href="https://medium.com/@christian.dussol/lost-in-the-ai-agent-ecosystem-heres-your-mental-model-4e545318207c">https://medium.com/@christian.dussol/lost-in-the-ai-agent-ecosystem-heres-your-mental-model-4e545318207c</a></td></tr><tr><td><h3><i class="fa-layer-group" style="color:$primary;">:layer-group:</i></h3></td><td><strong>From Prompts to Packages</strong></td><td>Layer 4 in practice, the Skills series</td><td><a href="skills-series/">skills-series</a></td></tr><tr><td><picture><source srcset="../.gitbook/assets/aaif-symbol-white-32.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/aaif-symbol-black-32.svg" alt="AAIF" data-size="line"></picture></td><td><strong>The Agentic AI Foundation</strong></td><td>The governance the Skills work sits on</td><td><a href="the-agentic-ai-foundation.md">the-agentic-ai-foundation.md</a></td></tr></tbody></table>
