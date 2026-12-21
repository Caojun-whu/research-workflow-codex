<h1 align="center">Research Workflow</h1>

<p align="center"><strong>从论文出发，以证据推进科研。</strong></p>

<p align="center">轻量化科研协作 Skill，支持 Baseline 复现、假设驱动的实验与跨会话持续研究。</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> · <a href="#科研工作流">科研工作流</a> · <a href="#项目结构">项目结构</a> · <a href="SKILL.md">Skill 规范</a> · <a href="references/records.md">记录示例</a>
</p>

---

## 快速开始

### 1. 让 AI 安装

在支持 Skill、能够操作文件的 AI Agent 中打开科研项目，发送以下提示词：

```text
请从以下仓库安装 research-workflow skill：
https://github.com/Caojun-whu/research-workflow-codex

根据当前环境的 Skill 规范安装到本项目中，
保留 SKILL.md 和 references/records.md，核验安装结果，
并告诉我如何使用该 Skill。
暂不初始化科研项目，也不启动实验。
```

Skill 本身无需安装 Python 依赖或运行初始化脚本。Agent 需要能够访问仓库及科研工作区，具体实验环境根据研究任务另行准备。

### 2. 开始一个科研任务

```text
使用 research-workflow，阅读 related_work/<论文名>/ 中的论文资料，
梳理论文实验并制定复现计划，先不要运行实验。
```

确认计划后，Agent 即可在约定的执行范围和资源预算内继续工作。

## 科研工作流

```mermaid
flowchart LR
    A["研究问题<br/>与已有证据"] --> B["制定计划"]
    B --> C{"用户确认"}
    C -->|已授权| D["执行实验"]
    D --> E["分析结果"]
    E -. 修正假设 .-> A
```

| **Baseline 复现** | **假设驱动的研究** |
| :--- | :--- |
| 梳理论文实验与数据，确定复现标准，对照论文报告值分析实际结果及差异。 | 提出可检验的研究假设，设计对照实验，根据证据判断下一步研究方向。 |
| **科研可视化** | **持续协作** |
| 按需生成科学、清晰、美观的论文级图表，用于展示实验结果和分析差异。 | 保留实验依据、研究决策、已有授权范围及下一步，支持跨会话续接。 |

工作流由当前研究任务驱动，不要求依次执行所有阶段。计划、分析、实验与交接均可独立开展。

## 项目结构

```text
project/
├── related_work/                # 论文及原始参考资料
│   └── <论文名>/
├── dataset/                     # 共用研究数据
├── reproduction/                # Baseline 复现
│   └── <方法名>/
│       ├── scripts/
│       ├── runs/
│       ├── checkpoints/
│       ├── figures/
│       ├── reproduction-plan.md
│       └── report.md
├── experiment/                  # 按研究主题组织自研实验
│   ├── scripts/                 # 跨主题共用脚本（按需）
│   └── <研究主题>/
│       ├── scripts/
│       ├── runs/
│       ├── checkpoints/
│       ├── figures/
│       ├── evaluation.md
│       └── results.md
├── AGENTS.md                    # 项目目标、环境与约束
├── brainstorm.md                # 研究假设与思考（按需）
└── handoff.md                   # 进度、证据与下一步
```

新项目初始化四个基础工作目录、`AGENTS.md` 和 `handoff.md`，其余目录与记录文件按需创建。已有项目直接续接，不重复初始化。

所有研究数据统一存放于 `dataset/`。原始论文、笔记和参考代码保持只读，实验使用工作副本，脚本及实验产物分类存放。

## 使用示例

| 研究目标 | 向 AI 提出请求 |
| :--- | :--- |
| 复现 Baseline | 我确认复现计划，请在约定范围内执行，记录实际结果。 |
| 探索研究思路 | 结合已有证据分析方法局限，提出可检验的研究假设。 |
| 设计自研实验 | 针对当前假设设计对照实验，明确评估协议和资源需求。 |
| 分析实验结果 | 对比 Baseline，生成合适的科研图表，分析证据是否支持原假设。 |
| 继续研究 | 阅读 `handoff.md`，检查已有实验状态，继续下一项已授权任务。 |

## 设计原则

- **目标优先。** 围绕研究问题开展工作，不机械执行固定流程；复现范围及成功标准由研究目标决定。
- **证据优先。** 保留负面结果与不确定性，不将单次提升视为充分证明。
- **复用优先。** 复用已有数据、代码、配置与日志，按需创建文件和开展验证。
- **有边界的自主协作。** 正式实验须先获得用户同意，授权范围内自主推进，避免不必要的打断。

## 文档

- [SKILL.md](SKILL.md) — 科研工作流程、项目规范与执行边界。
- [记录示例](references/records.md) — 计划、报告、假设、运行记录、评估、结果及交接的按需参考格式。

## 许可与致谢

本项目改编自 [skJack/research-workflow](https://github.com/skJack/research-workflow)，遵循 [Apache License 2.0](LICENSE)。
