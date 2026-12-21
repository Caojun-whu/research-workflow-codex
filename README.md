<h1 align="center">Research Workflow</h1>

<p align="center"><strong>From papers to evidence.</strong></p>

<p align="center">A lightweight research skill for baseline reproduction, hypothesis-driven experiments, and continuous research collaboration.</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> · <a href="#research-workflow">Workflow</a> · <a href="#project-structure">Project Structure</a> · <a href="SKILL.md">Skill</a> · <a href="references/records.md">Record Examples</a>
</p>

---

## Quick Start

### 1. Ask your AI to install

Open your research project with a file-capable AI agent that supports skills. Paste the following prompt:

```text
Install the research-workflow skill from:
https://github.com/Caojun-whu/research-workflow-codex

Use the skill location supported by your environment for this project.
Preserve SKILL.md and references/records.md, verify the installation,
and tell me how to invoke the skill.
Do not initialize the project or start experiments yet.
```

The skill itself requires no Python dependencies or initialization scripts. Your agent needs access to the repository and your research workspace; experimental environments are prepared separately.

### 2. Start with a research task

```text
Use research-workflow to examine the paper in related_work/<paper>/,
identify its experiments, and propose a reproduction plan.
Do not run experiments yet.
```

Once you approve a plan, the agent can proceed within the agreed scope and resource budget.

## Research Workflow

```mermaid
flowchart LR
    A["Research question<br/>and existing evidence"] --> B["Plan"]
    B --> C{"User approval"}
    C -->|Approved| D["Execute"]
    D --> E["Analyze results"]
    E -. Refine .-> A
```

| **Baseline reproduction** | **Hypothesis-driven research** |
| :--- | :--- |
| Review the paper's experiments and available data, set reproduction criteria, and compare actual results with reported values. | Develop testable hypotheses, design controlled experiments, and use the evidence to decide what to try next. |
| **Scientific visualization** | **Continuous collaboration** |
| Use meaningful, publication-quality figures where appropriate to communicate results and investigate discrepancies. | Preserve experimental evidence, research decisions, approved resource limits, and next steps across sessions. |

The workflow is task-driven, not a mandatory sequence. Ask for a plan, an analysis, an experiment, or a handoff independently.

## Project Structure

```text
project/
├── related_work/                # Papers and original reference materials
│   └── <paper>/
├── dataset/                     # Shared research data
├── reproduction/                # Baseline reproduction
│   └── <method>/
│       ├── scripts/
│       ├── runs/
│       ├── checkpoints/
│       ├── figures/
│       ├── reproduction-plan.md
│       └── report.md
├── experiment/                  # Original research by topic
│   ├── scripts/                 # Scripts shared across topics (optional)
│   └── <topic>/
│       ├── scripts/
│       ├── runs/
│       ├── checkpoints/
│       ├── figures/
│       ├── evaluation.md
│       └── results.md
├── AGENTS.md                    # Project goals, environment, constraints
├── brainstorm.md                # Hypotheses and research ideas (as needed)
└── handoff.md                   # Progress, evidence, and next steps
```

The four top-level work directories, `AGENTS.md`, and `handoff.md` are initialized for a new project. Other directories and records are created as needed. Existing projects are resumed without reinitialization.

All research data lives in `dataset/`. Original papers, notes, and reference code remain read-only; experiments use working copies. Scripts and artifacts are organized in their respective work directories.

## Example Prompts

| Goal | Ask your AI |
| :--- | :--- |
| Reproduce a baseline | I approve the reproduction plan. Execute it within the agreed scope and report actual results. |
| Explore an idea | Examine existing evidence, identify limitations, and propose testable research hypotheses. |
| Design an experiment | Design a controlled experiment for the current hypothesis, including evaluation and resource requirements. |
| Analyze results | Compare the results with the baseline, create suitable scientific figures, and assess whether the evidence supports the hypothesis. |
| Resume research | Read `handoff.md`, check ongoing experiments, and continue the next authorized task. |

## Research Principles

- **Purpose before process.** Work on the research question, not a rigid checklist. Reproduction scope and success criteria depend on the research goal.
- **Evidence before claims.** Keep negative results and uncertainty; do not treat a single improvement as conclusive proof.
- **Reuse before complexity.** Reuse existing data, code, configurations, and logs. Create files and tests only when useful.
- **Autonomy within boundaries.** Formal experiments require prior user approval. Continue within the approved scope without unnecessary interruptions.

## Documentation

- [SKILL.md](SKILL.md) — workflow, project conventions, and execution boundaries.
- [Record examples](references/records.md) — optional reference formats for plans, reports, hypotheses, runs, evaluations, results, and handoffs.

## License & Acknowledgments

Adapted from [skJack/research-workflow](https://github.com/skJack/research-workflow). Licensed under the [Apache License 2.0](LICENSE).
