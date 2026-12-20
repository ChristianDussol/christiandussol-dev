---
description: >-
  A governed MCP server and three composable Kyverno Skills. Where the boundary
  lives in auditable infrastructure rather than in a prompt you hope holds.
---

# The agentic layer

The top floor, where the question stops being whether an agent can call a tool and becomes whether that call can be identified, scoped and logged.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/aaif-symbol-white-32.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/aaif-symbol-black-32.svg" alt="AAIF" data-size="line"></picture></td><td><strong>Governance: a governed MCP server</strong></td><td>Least privilege declared in the protocol metadata and enforced in the policy module, with an architecture test that fails if the layers ever cross. Runs offline.</td><td><a href="governed-mcp-server.md">governed-mcp-server.md</a></td></tr><tr><td><img src="../../.gitbook/assets/kyverno-icon-32.svg" alt="Kyverno" data-size="line"></td><td><strong>Policy: three composable Skills for Kyverno governance</strong></td><td>bad-policy.yaml ships on purpose and scores 1 out of 8. The auditor names the production issues hidden in YAML that looked correct.</td><td><a href="kyverno-skills.md">kyverno-skills.md</a></td></tr></tbody></table>
