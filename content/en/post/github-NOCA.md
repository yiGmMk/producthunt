---
title: NOCA
date: 2026-12-22T23:05:45+08:00
draft: False
image: https://images.unsplash.com/photo-1594380711123-3677496ab874?ixid=M3w0NjAwMjJ8MHwxfHJhbmRvbXx8fHx8fHx8fDE3OTc5NTE5MTB8&ixlib=rb-4.1.0
tags: ['github',AI agents, computer use automation, sandbox security]
categories: ['github']
---

# [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/noca-dark.svg">
    <img src="docs/readme/noca-light.svg" width="820" alt="NVIDIA-Labs Open Computer Agent (NOCA)">
  </picture>
</p>

<h3 align="center">Run AI agents across multiple desktops from one terminal.</h3>

<p align="center">
  <a href="https://github.com/NVIDIA"><img src="docs/readme/nvidia.svg" alt="NVIDIA"></a>
  <a href="https://arxiv.org/abs/2612.29645"><img src="docs/readme/arxiv.svg" alt="arXiv 2612.29645"></a>
  <a href="https://arxiv.org/pdf/2612.29645"><img src="docs/readme/paper.svg" alt="NOCA paper (PDF)"></a>
  <a href="https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope"><img src="docs/readme/blog.svg" alt="Blog NVIDIA"></a>
  <a href="LICENSE"><img src="docs/readme/license.svg" alt="License: Apache 2.0"></a>
</p>

<p align="center">
  <strong>
  <a href="https://nvidia-noca.docs.buildwithfern.com/noca/docs/overview">Docs</a> &nbsp;·&nbsp;
  <a href="https://nvidia-noca.docs.buildwithfern.com/noca/docs/quickstart">Quick Start</a> &nbsp;·&nbsp;
  <a href="docs/cli/README.md">CLI Reference</a> &nbsp;·&nbsp;
  <a href="examples/demos/README.md">Examples</a> &nbsp;·&nbsp;
  <a href="https://arxiv.org/abs/2612.29645">Paper</a> &nbsp;·&nbsp;
  <a href="https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope">Blog</a> &nbsp;·&nbsp;
  <a href="SECURITY.md">Security</a>
  </strong>
</p>

**NOCA** is an experimental toolkit for researchers studying secure computer use by AI agents across desktop applications, browsers and terminals. Use it to run a task on an isolated target machine, vary the models used for planning and execution, and inspect tool approvals, recorded actions and outcomes.

NOCA provides the agent and tools to configure, run, and inspect experiments. [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) provides the sandbox the agent runs in, with runtime controls for filesystem and network access. The target machine is separate from the agent sandbox; its controllers act through the target user's session.

https://github.com/user-attachments/assets/e2138b01-bcf1-4cb4-9120-080ea8edf0b7

<p align="center">
  <sub>An example experiment with eight VMs, eight sandboxes and eight tasks running in parallel, scripted from one terminal.</sub>
</p>

Start with the [quickstart](hosted_docs/docs/quickstart/index.mdx) to set up NOCA, run your first task, and inspect its answer and recorded actions. Then choose a task from the [repeatable examples](examples/demos/README.md).

## Research focus

- **Security controls:** study how sandbox policies, credential separation and tool approvals constrain agent access and actions.
- **Planning and execution:** investigate how agents turn natural-language goals into actions across graphical applications, browsers and shells.
- **Model configurations:** compare models used for planning, execution and assessment.
- **Task analysis:** inspect recorded actions, intermediate state and outcomes to study agent behavior and failure cases.

The code, setup guides and example runs support experimentation and evaluation.

## Benchmark Results

These results come from NOCA runs with the models listed below. For OSWorld, the first percentage shows the share of tasks completed in full. The percentage in parentheses includes partial credit.

| Benchmark | Model | Tasks | Metric | Result |
| --- | --- | ---: | --- | ---: |
| OSWorld 1.0 | Claude Opus 5.5 | 360 | Full success (partial credit) | **88.1% (90.8%)** |
| OSWorld 2.1 | Claude Opus 5.5 | 108 | Full success (partial credit) | **44.4% (83.0%)** |
| WebArena-Verified | Claude Opus 5.5 | 678 of 812 | Pass rate | **76.4%** |
| MyPCBench | Claude Opus 4.8 | 184 | Perfect tasks | **63.6%** |
| MyPCBench | GPT-5.6-sol | 184 | Perfect tasks | **60.3%** |
| WeaveBench | Claude Opus 4.7 | 114 | Pass rate (score ≥ 0.80) | **42.1%** |

## What is in this repository

| Component | What it does | Start here |
| --- | --- | --- |
| **CLI** (Go) | Creates and manages VMs and agent sandboxes, routes model requests, and starts and monitors tasks. | [CLI documentation](docs/cli/README.md) |
| **Agent** (Python) | Experimental planning, tool execution and result assessment with computer, browser and terminal tools. Runs inside an [OpenShell](https://github.com/NVIDIA/OpenShell) sandbox. | [`agent/`](agent/) and [agent documentation](agent/docs/README.md) |
| **VM services** | HTTPS services on the target machine that let the agent control its screen, browser and terminal. Published as GitHub release archives and installed by the CLI. | [VM usage](docs/cli/README.md#vm-usage) |
| **Documentation site** | Setup guides, architecture notes and CLI reference, built with Fern from `hosted_docs/`. | [`hosted_docs/`](hosted_docs/README.md) |

## How it works

![NOCA architecture: the operator drives the CLI, which creates an OpenShell sandbox running the agent, which controls the target VM through HTTPS tool services](docs/architecture.svg)

1. You or your automation run CLI commands. The CLI provisions a target VM (Multipass, or your own machine over SSH) and starts the computer, browser and terminal services on it.
2. The CLI creates an OpenShell sandbox from the agent image and links it to the VM.
3. The agent in the sandbox calls the VM's services over HTTPS and asks the model endpoint you configured what to do next. The CLI's router keeps provider credentials out of the sandbox.
4. Task state and execution events are saved for inspection. You can read logs, respond to input requests, review tool approvals and control task execution through the CLI.

See the [architecture overview](docs/architecture.md) and the [agent architecture](agent/docs/architecture.md) for details.

## Run an experiment

Follow the [quickstart](hosted_docs/docs/quickstart/index.mdx) to set up NOCA, run a desktop observation task and inspect the answer and event log.

After that, choose a task from the [repeatable examples](examples/demos/README.md). The landing page explains what each example does and links to its task prompt, input files, setup, model settings, and expected result.

For example, the photo colour-grading task applies the style of an original/edited reference pair to another image.

## The agent

The agent is a Python package in [`agent/`](agent/), built on [Pydantic AI](https://ai.pydantic.dev). It is published as the container image `ghcr.io/nvidia/noca`, which the CLI pulls and verifies when it creates a sandbox.

- **Agent roles:** a planner proposes steps, executors act through computer, browser or terminal tools, and an assessor evaluates results against task requirements.
- **Approvals and feedback:** configurable tool approvals and input requests let a researcher inspect actions and provide feedback during a run.
- **Model configuration:** planning and execution roles can use different OpenAI-compatible endpoints. The assessor uses the planner model configuration. No model weights are bundled.
- **Tool access:** connect tools from [MCP servers](agent/docs/guides/mcp.md), or send direct controller requests without a model in [Lite mode](agent/docs/guides/lite.md).

To run the agent on its own, follow the [agent README](agent/README.md).

## Example experiments

### Inspect a recorded run

A real OSWorld 2.1 run of the same colour-grading task is available in the [NOCA traces dataset](https://huggingface.co/datasets/ssam12345/OSWorld-NOCA-Traces). Task `061` in run `weekly-2.1-full-20261119T234636Z-c15bb5c` used agent revision `c15bb5c`. This is a recorded benchmark run, not output from the quickstart or a run of the current release. Dataset access is currently restricted.

At prediction 7, the [trajectory](https://huggingface.co/datasets/ssam12345/OSWorld-NOCA-Traces/blob/main/osworld-v2/weekly-2.1-full-20261119T234636Z-c15bb5c/runs-a1/061-a1/20261120T090812549453Z/tasks/061/runs/20261120T090812801659Z/tasks/061/traj.jsonl) records a terminal action that saves the edited photo and checks the file. Selected output from that action, which returned code `0`:

```text
-rw-r--r-- 1 user user 8640099 Nov 20 17:14 IMG_7318_edited.jpg
JPEG (6048, 8064) RGB 596
```

Selected fields from the same run's [summary](https://huggingface.co/datasets/ssam12345/OSWorld-NOCA-Traces/blob/main/osworld-v2/weekly-2.1-full-20261119T234636Z-c15bb5c/runs-a1/061-a1/20261120T090812549453Z/tasks/061/runs/20261120T090812801659Z/tasks/061/summary.json):

```json
{
  "score": 1.0,
  "predictions": 25,
  "agent_status": "succeeded",
  "terminal_commands": 7,
  "used_requests": 27
}
```

The summary reports task completion and the benchmark score. This run used terminal operations as well as desktop interactions. For your own runs, inspect [task events](agent/docs/guides/budgets-and-audit.md#audit-traces), the result and saved artifacts.

Each recording shows an individual NOCA run, sped up to about three minutes with the steps captioned on screen. Results depend on the configured model, task and target environment.

### Find where a photo was taken

From a single street photo, the agent reads the signs, matches the scene in Google Street View and returns the coordinates.

https://github.com/user-attachments/assets/2f68761d-dc42-4a77-93a1-262c21661948

### Book a train trip for two

It plans a multi-leg rail journey on a booking site while following the traveler's constraints on dates, transfers and cost.

https://github.com/user-attachments/assets/d3928f07-ad0a-4bce-8e09-d0762ca12348

### Rebuild a 3D part from a video

It watches a reference video of a CAD session, then reproduces the part in SolveSpace and saves it.

https://github.com/user-attachments/assets/f2dd43c8-aed5-406a-ad79-3860633a15aa

### Resolve co-author comments in Overleaf

It works through review comments in a shared LaTeX project while other authors are editing.

https://github.com/user-attachments/assets/ab6fc91f-66b4-477d-a40b-54a517683398

### Fix a heart-rate monitor circuit board

In KiCad, it adds the missing analog front-end chip, wires it into the schematic and routes the copper on the board.

https://github.com/user-attachments/assets/038f621f-9bc9-4807-9cf4-c246461f04a9

## Documentation

| Topic | Where |
| --- | --- |
| CLI commands, configuration, sandboxes and VMs | [CLI documentation](docs/cli/README.md) |
| Agent install, configuration and architecture | [Agent documentation](agent/docs/README.md) |
| CLI architecture and task protocol | [Architecture](docs/architecture.md), [CLI protocol](docs/cli-protocol-spec.md) |
| MCP servers in sandboxes | [MCP support](docs/mcp-support.md) |
| Signed agent images | [Signed agent](docs/signed-agent.md) |
| Credential storage, SSH and file transfer | [Credential storage](docs/credential-storage.md), [SSH transport](docs/ssh-transport.md), [VM transfer](docs/vm-transfer.md) |
| Dev container and local CI | [Dev container](docs/dev-container.md), [Local GitHub Actions](docs/local-github-actions.md) |

## Citation

If you use NOCA in your research, please cite [our paper](https://arxiv.org/abs/2612.29645).

```bibtex
@article{li2026noca,
  title = {{NVIDIA-Labs Open Computer Agent (NOCA)}: Secure, Scalable Computer Use},
  author = {Li, Xuelin and Pillai, Abhishek and Nayak, Samir Kumar and Chen, Yuan and
            Shrimali, Samyak and Somayajula, Sanjana and Fu, Michael and Murphy, Kris and Sessions, Nicola},
  journal = {arXiv preprint arXiv:2612.29645},
  year = {2026},
  url = {https://arxiv.org/abs/2612.29645}
}
```

## Community

- **Bugs and feature requests:** [GitHub Issues](https://github.com/NVIDIA/NOCA/issues). See [SUPPORT.md](SUPPORT.md) for what we can help with.
- **Security vulnerabilities:** follow [SECURITY.md](SECURITY.md). Do not open a public issue.
- **Contributing, conduct and governance:** [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), [GOVERNANCE.md](GOVERNANCE.md) and [MAINTAINERS.md](MAINTAINERS.md).

## License

Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.

NVIDIA-authored project code is licensed under the Apache License 2.0; see [LICENSE](LICENSE). Third-party components retain their own license terms.

| Source or collection | Component | License terms | License and notice files |
| --- | --- | --- | --- |
| [`agent/`](agent/) | NOCA Python agent source | Apache-2.0 for NVIDIA-authored code; dependencies retain their own terms | [`agent/LICENSE`](agent/LICENSE), [`agent/NOTICE`](agent/NOTICE), and [agent dependency scope](THIRD_PARTY_NOTICES.md#agent-source) |
| [`3p_agents/codex/`](3p_agents/codex/README.md) | Local Codex harness and image build | Apache-2.0 for the harness and OpenAI Codex CLI; incorporated components retain their terms | [Codex third-party notices](3p_agents/codex/THIRD_PARTY_NOTICES.md), retained upstream LICENSE and NOTICE |
| [`internal/vmdashboard/assets/vendor/novnc/`](internal/vmdashboard/assets/vendor/novnc/) | noVNC 1.6.0 and incorporated DES code | MPL-2.0, BSD-2-Clause, and BSD-3-Clause | [`LICENSE.txt`](internal/vmdashboard/assets/vendor/novnc/LICENSE.txt), [`LICENSE.MPL-2.0`](internal/vmdashboard/assets/vendor/novnc/docs/LICENSE.MPL-2.0), [`LICENSE.BSD-2-Clause`](internal/vmdashboard/assets/vendor/novnc/docs/LICENSE.BSD-2-Clause), [`LICENSE.BSD-3-Clause`](internal/vmdashboard/assets/vendor/novnc/docs/LICENSE.BSD-3-Clause), and retained copies under [`third_party/licenses/vendor/noVNC/`](third_party/licenses/vendor/noVNC/) |
| [`internal/vmdashboard/assets/vendor/novnc/lib/vendor/pako/`](internal/vmdashboard/assets/vendor/novnc/lib/vendor/pako/) | pako | MIT | [`internal/vmdashboard/assets/vendor/novnc/lib/vendor/pako/LICENSE`](internal/vmdashboard/assets/vendor/novnc/lib/vendor/pako/LICENSE) and retained copy [`third_party/licenses/vendor/noVNC/LICENSE.pako-MIT`](third_party/licenses/vendor/noVNC/LICENSE.pako-MIT) |
| Generated noVNC bundle | Babel helpers | MIT | [`internal/vmdashboard/assets/vendor/novnc/licenses/babel/LICENSE`](internal/vmdashboard/assets/vendor/novnc/licenses/babel/LICENSE) and retained copy [`third_party/licenses/vendor/babel/LICENSE`](third_party/licenses/vendor/babel/LICENSE) |
| Generated noVNC bundle | regenerator-runtime | MIT | [`internal/vmdashboard/assets/vendor/novnc/licenses/regenerator-runtime/LICENSE`](internal/vmdashboard/assets/vendor/novnc/licenses/regenerator-runtime/LICENSE) and retained copy [`third_party/licenses/vendor/regenerator-runtime/LICENSE`](third_party/licenses/vendor/regenerator-runtime/LICENSE) |
| [`third_party/licenses/go-stdlib/go1.26.12/`](third_party/licenses/go-stdlib/go1.26.12/) | Go 1.26.12 runtime and standard library | BSD-3-Clause and additional permissive notices | [`LICENSE`](third_party/licenses/go-stdlib/go1.26.12/LICENSE), [`PATENTS`](third_party/licenses/go-stdlib/go1.26.12/PATENTS), and [`THIRD_PARTY_NOTICES`](third_party/licenses/go-stdlib/go1.26.12/THIRD_PARTY_NOTICES) |
| [`third_party/licenses/go/`](third_party/licenses/go/) | Versioned Go modules listed in [`THIRD_PARTY_DEPENDENCIES.csv`](THIRD_PARTY_DEPENDENCIES.csv) | Per component: MIT, BSD-2-Clause, BSD-3-Clause, or Apache-2.0 | Retained `LICENSE`, `LICENSE.txt`, `NOTICE`, `PATENTS`, and license-declaration `README.md` files in the versioned module directories |
| [`third_party/licenses/npm/`](third_party/licenses/npm/) | `eval`, `format`, `khroma`, `require-like`, minimatch, and its matcher and brace-expansion dependencies | MIT and BlueOak-1.0.0, per component | Retained upstream license files or README declarations in each versioned package directory |
| [Shared package licenses](third_party/licenses/README.md) | Python, Rust, native, and Ubuntu package notices used by the controllers and agent image | Per-component terms, including GPL/LGPL, runtime exceptions, and Microsoft runtime terms | [Combined summary](third_party/licenses/SUMMARY.csv), retained notices grouped by package/version, and source provenance |
| [Artifact inventories](third_party/inventories/README.md) | Inspected controller archives and Ubuntu 24.04 agent image additions | Component and platform scope is recorded for each artifact | Archive/image identities, original source and member paths, source-delivery records, and open review items |

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for attribution and distribution scope, [third_party/licenses/README.md](third_party/licenses/README.md) for the retained-license index, and [THIRD_PARTY_NPM_DEPENDENCIES.csv](THIRD_PARTY_NPM_DEPENDENCIES.csv) for the complete documentation dependency inventory. Public-release preparation is tracked in [OPEN_SOURCE_CHECKLIST.md](OPEN_SOURCE_CHECKLIST.md).

## External materials

NOTICE AND DISCLAIMER: This software automatically retrieves, accesses or interacts with external materials.  Those retrieved materials are not distributed with this software and are governed solely by separate terms, conditions and licenses.  You are solely responsible for finding, reviewing and complying with all applicable terms, conditions, and licenses, and for verifying the security, integrity and suitability of any retrieved materials for your specific use case. This software is provided "AS IS", without warranty of any kind. The author makes no representations or warranties regarding any retrieved materials, and assumes no liability for any losses, damages, liabilities or legal consequences from your use or inability to use this software or any retrieved materials. Use this software and the retrieved materials at your own risk.

Automatic NVIDIA retrievals include [OpenShell releases](https://github.com/NVIDIA/OpenShell/releases),
[NOCA agent images](https://github.com/NVIDIA/NOCA/pkgs/container/noca),
and [NOCA services release archives](https://github.com/NVIDIA/NOCA/releases).
The agent image build uses `nvcr.io/nvidia/base/ubuntu:24.04` from NVIDIA's registry.
Configured model providers, MCP servers, and remote services retain their own
terms. See [agent container publishing evidence](agent/docs/container-publishing.md)
for the image's base, source delivery, and attribution locations.
