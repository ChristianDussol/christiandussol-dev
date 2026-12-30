---
description: >-
  Director of Engineering building cloud-native platforms for Treasury and
  Capital Markets. Why I write, what guides the work, and where the field is
  heading.
---

# About

I build cloud-native platforms for Treasury & Capital Markets. What I write about is making agentic AI governable and auditable from a regulated seat, with the FinOps question in front: what an agent spends, and who can account for it. This site is where that work gets published: the deep-dives, the labs, the patterns that survived contact with production.

### How I got here

I've spent more than two decades in financial services technology. The last several years have been at the intersection of two domains that don't naturally meet: cloud-native and capital markets. Treasury platforms are conservative by necessity: they handle real money, real regulation, real consequences. Cloud-native engineering is fast-moving, opinionated, and assumes a tolerance for change that financial systems rarely have.

Bridging the two is the work I find most interesting. It requires holding two competing values at once: speed and stability, abstraction and accountability, innovation and audit. Most of what I write here comes from trying to live in that tension productively.

I'm Director of Engineering in financial services, leading cloud and platform engineering. Outside that role I contribute to the CNCF community through programme committees, CFP review and a technical review panel. The [Community](community/) page has the roles and the dates.

### Why I write

I started writing because I wanted to make sense of what I was building. Internal documentation was never enough: it captured decisions, but not the reasoning that produced them. Writing publicly forced me to be honest about what I actually understood versus what I was just nodding along to.

What started as personal clarification became a public corpus, and it spans three communities that each hold part of the problem: CNCF for the technical foundation (Kubernetes, OpenTelemetry, Kyverno, platform engineering), FINOS for the domain and its governance, AAIF for the agentic protocols (MCP, AGENTS.md). The series share one underlying question: how does this technology actually behave when you deploy it in a regulated, cost-conscious environment with real users and real constraints? That's the angle I find most absent in the cloud-native discourse, and the one I try to fill.

The series are written for someone meeting the project for the first time. They exist to make these projects discoverable, so the explanation comes before the opinion.

I write in English because that's where my technical community lives. I publish on Medium, LinkedIn, and GitHub because that's where engineers discuss this work. This site is the index: the canonical place where everything comes together.

### What guides the work

A few principles, less as slogans than as constraints I impose on myself.

**Substance over hype.** I don't write opinion pieces about technologies I haven't deployed. I don't claim "first ever" or quote fabricated statistics. If I'm uncertain about something, I say so. The cloud-native community has too much marketing dressed as engineering. I'd rather publish one careful article than ten breathless ones.

**Build before talking.** Every series I publish starts with running code, applied policies, tested artifacts. The repo on GitHub is the proof: the [Knowledge Hub](knowledge-hub.md) indexes all of them, and the [Labs](labs/) are the ones you can run yourself. The article is the explanation. Reverse that order and you produce theory dressed as practice, which is exactly what the field doesn't need more of.

**Publication is gated on terrain.** A piece ships when there is something real behind it.

**AI amplifies judgment.** I work with AI tools, Claude Code primarily, and what they amplify is judgment I already have. Every Skill I build, every article I publish, encodes expertise I've actually earned. Packaging knowledge you wish you had, rather than knowledge you've lived, produces confident mistakes at scale. I try not to make that mistake.

### What I'm working toward

The next decade of platform engineering won't look like the last one. The Helm charts and CI pipelines that defined the role are giving way to something different: AI agent architectures, governed Kubernetes platforms, and live composition of capabilities at runtime.

Kubernetes is being reshaped from the hardware upward to carry this. Allocation, serving, routing, and the agentic layer forming above them are converging into a single stack, one where the platform stops counting resources and starts reasoning about them. Whether that direction holds, and how fast, is still open. Mapping it, from a seat where deploying the model is the easy part and operating it under constraint is the real work, is what most of my current writing is about.

### Where to start

Navigation lives on the home page, which maps the series and the sections. If you want one recommendation instead: [**Field Notes**](field-notes/). The deep-dives prove what I know. Field Notes shows how I decide, including the times I got it wrong, and that is the faster way to work out whether we think alike.

If any of this resonates, if you're building at the same intersection, or thinking about it, I'd be glad to hear from you.

***

### Find me

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><h3><i class="fa-linkedin" style="color:$primary;">:linkedin:</i></h3></td><td><strong>LinkedIn</strong></td><td>Where the posts and the carousels go out, and where most of the conversation happens.</td><td><a href="https://linkedin.com/in/christiandussol">https://linkedin.com/in/christiandussol</a></td></tr><tr><td><h3><i class="fa-medium" style="color:$primary;">:medium:</i></h3></td><td><strong>Medium</strong></td><td>Where the long-form originals live. Every deep-dive on this site points back to its Medium article.</td><td><a href="https://medium.com/@christian.dussol">https://medium.com/@christian.dussol</a></td></tr><tr><td><h3><i class="fa-github" style="color:$primary;">:github:</i></h3></td><td><strong>GitHub</strong></td><td>The code behind the writing, across three organizations.</td><td><a href="https://github.com/ChristianDussol">https://github.com/ChristianDussol</a></td></tr></tbody></table>
