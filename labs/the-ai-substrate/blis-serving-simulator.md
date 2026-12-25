---
description: >-
  What a CPU-only inference simulator lets you learn about serving, and the
  point where silicon becomes unavoidable.
---

# Serving: what a simulator lets you learn without a GPU

**What it shows.** BLIS is a CPU-only, deterministic discrete-event simulator for LLM inference serving. This lab does not try to teach it exhaustively. It asks one question and answers it with commands you can run: **what can you actually learn about serving without touching a GPU, and where does silicon become unavoidable?**

Three labs. A survey of what the tool lets you declare, concluding nothing. One baseline run, to see it work and learn to read its output. Then roofline against trained-physics latency models, which is where calibration stops being an abstraction.

The grid underneath is what makes it more than a tutorial. Every mechanism gets three separate questions that are easy to collapse into one: can I **declare** it, is the mechanism **and its cost** modeled, and does that cost **match real hardware**? A flag that exists does not prove the simulator models what the dimension costs.

**What it needs.** Go 1.24, jq, about 2 GB of disk. Runs in seconds on a laptop. No GPU, and that is the point.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><picture><source srcset="../../.gitbook/assets/medium-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/medium-mark-32-light.svg" alt="Medium" data-size="line"></picture></td><td><strong>Medium article</strong></td><td>Exploring inference architecture without a GPU cluster (concept brief)</td><td><a href="https://medium.com/@christian.dussol/exploring-inference-architecture-without-a-gpu-cluster-concept-brief-49786a876fe9">https://medium.com/@christian.dussol/exploring-inference-architecture-without-a-gpu-cluster-concept-brief-49786a876fe9</a></td></tr><tr><td><picture><source srcset="../../.gitbook/assets/github-mark-32-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/github-mark-32-light.svg" alt="GitHub" data-size="line"></picture></td><td><strong>GitHub lab</strong></td><td>blackbox-inference-simulator</td><td><a href="https://github.com/christian-dussol-ai-native/blackbox-inference-simulator">https://github.com/christian-dussol-ai-native/blackbox-inference-simulator</a></td></tr><tr><td><h3><i class="fa-file-lines" style="color:$info;">:file-lines:</i></h3></td><td><strong>The writing behind it</strong></td><td>Serving: llm-d</td><td><a href="../../ai-native/kubernetes-as-ai-substrate/serving-llm-d.md">serving-llm-d.md</a></td></tr><tr><td><h3><i class="fa-linkedin" style="color:$primary;">:linkedin:</i></h3></td><td><strong>LinkedIn Pulse</strong></td><td>The same piece on LinkedIn</td><td><a href="https://www.linkedin.com/pulse/exploring-inference-architecture-without-gpu-cluster-concept-dussol-t1w4e/">https://www.linkedin.com/pulse/exploring-inference-architecture-without-gpu-cluster-concept-dussol-t1w4e/</a></td></tr></tbody></table>

## What I learned

{% hint style="warning" icon="circle-minus" %}
The third level is mostly out of reach on a CPU, and saying so is the lab. BLIS publishes a calibration scope, 7 to 9% median error over 36 validation experiments on H100, A100 and L40S. Outside that scope fidelity is unknown, and no amount of CPU experimentation will establish it. That is a limit to state, not one to work around.
{% endhint %}

Writing the expectation down before running is the only part of the method I would call non-negotiable. The gap between what you predicted and what the simulator printed is the whole lesson, and it evaporates the moment you reconstruct it afterwards. Especially when the prediction was wrong.

Determinism changes what a lab can promise. Same seed, same version, same flags, identical output to the bit. A reader can reproduce a number rather than trust it, which is rare enough in this field to be worth the constraint.

And the honest caveat has to be first, not last. Simulated is not measured. Every number here is the output of a latency model, and the only defensible way to use one is to say so.
