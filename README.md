# Agent-Team 项目研究：角色、提示词、工具、Harness

一次对 GitHub 上"多智能体团队做代码开发"项目的系统调研，产出**可回查的分析**与**原封不动的提示词原文**。

采集时间：2026-11-30（两轮检索：GitHub API + Bing/百度多关键词）

---

## 怎么读

| 顺序 | 文档 | 内容 |
|---|---|---|
| 1 | [docs/00-项目清单.md](docs/00-项目清单.md) | 40+ 项目的分级清单（团队型 / 角色库 / Harness / 单 Agent / 方法论） |
| 2 | [docs/01-筛选.md](docs/01-筛选.md) | 5 条筛选标准、入选 5 个 / 落选理由、以及"是不是一个 loop"的逐项判定 |
| 3 | [docs/02-角色拆分与提示词设计.md](docs/02-角色拆分与提示词设计.md) | **角色怎么拆、prompt 怎么组织**：5 种拆分范式 + 提示词结构解剖 + 横向对比 |
| 4 | [docs/03-工具与技能矩阵.md](docs/03-工具与技能矩阵.md) | **角色专属工具 vs 共用工具**：逐条列出工具名、作用、输入、输出、谁能用 |
| 5 | [docs/04-harness架构与约束机制.md](docs/04-harness架构与约束机制.md) | **源码层的 harness 实现**：8 层约束模型，项目是怎么用代码而不是 prompt 约束 LLM 的 |
| 6 | [docs/05-角色拓扑图.html](docs/05-角色拓扑图.html) | **看图**：8 个项目的角色拓扑（像素小人 + 输入输出箭头 + 每个角色的最简工具名），离线可看 |

---

## 目录结构

**本仓库只收"结论"与"原文"两类东西**：`docs/` 是我写的分析，`prompts-original/` 是原封不动抄下来的提示词。
其余用于采集和验证的材料（源码快照、检索脚本、团队实战记录、日志）体积大或含临时产物，全部留在本地 `_local/`，**不入版本库**（见 `.gitignore` 白名单）。

```
agent_team/
├── README.md                     ← 本文件
├── .gitignore                    ← 白名单：只放行 docs/ 与 prompts-original/
├── docs/                         ← 我写的分析（与原文严格分离）
│   ├── 00-项目清单.md
│   ├── 01-筛选.md
│   ├── 02-角色拆分与提示词设计.md
│   ├── 03-工具与技能矩阵.md
│   ├── 04-harness架构与约束机制.md
│   └── 05-角色拓扑图.html         ← 8 个项目的角色划分图（像素小人 + 输入输出箭头）
├── prompts-original/             ← 原始提示词，原封不动，保持上游路径
│   ├── MANIFEST.md               ← 文件数 / commit / 路径映射
│   ├── metagpt/                  ← metagpt/prompts/ + metagpt/roles/
│   ├── edict/                    ← agents/（12 个 SOUL.md + GLOBAL.md + groups/）+ agents.json
│   ├── deer-flow/                ← lead_agent/prompt.py + subagents/{config.py,builtins/}
│   ├── ruflo/                    ← .agents/skills/（135 个 SKILL.md）+ v3-agents/（5 个 yaml）
│   ├── agency-agents/            ← engineering/test/product/project-management（88 个角色）+ divisions.json + tools.json
│   ├── paperclip/                ← teams-catalog + rules（globs 作用域约束）
│   ├── swarm-forge/              ← swarmforge/ 全量（constitution.prompt + articles/ + roles/）
│   └── software-dev-team-skill/  ← agents/（5 人）+ references/ + README
└── _local/                       ← 本地材料，不入 Git
    ├── repos/                    ← 8 个项目的浅克隆（git depth=1）
    ├── scripts/                  ← 检索、表格生成、几何校验脚本
    │   ├── search_github.py  lookup_known.py  filter1.py  mk_table.py
    │   ├── search_round2.py  lookup_round2.py
    │   └── _probe_all.js         ← 从 05 图现场提取绘图代码，校验卡片越界/重叠/文字出界
    ├── data/                     ← 两轮检索的原始 JSON 快照
    ├── team-fwp/                 ← 把上面 8 个项目的经验落成一支可运行团队的实战记录
    │   ├── 00-TEAM.md            ← 团队契约：8 条铁律（每条都指回某项目的做法）+ 路由 + 门禁
    │   ├── roles/                ← 4 个角色 prompt（产品/架构/工程/QA）
    │   └── plaintext.ps1         ← 本机 DLP 明文还原的统一入口
    └── logs/                     ← 构建、回放、校验的原始日志
```

---

## 入选的 8 个项目

第一轮（GitHub Search API）：

| 项目 | 团队形态 | 一句话 |
|---|---|---|
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | SOP 流水线 | 把软件公司工序写成代码：PM→架构师→PM→工程师→QA，靠共享消息池交接 |
| [edict](https://github.com/cft0808/edict) | 权力分离 | 三省六部制，12 个进程级隔离的 agent，靠"提案/否决/执行/监督"分权 |
| [deer-flow](https://github.com/bytedance/deer-flow) | 上下文隔离 | 1 个 lead + 按需生成的 subagent，工具白名单与预算做到最细 |
| [ruflo](https://github.com/ruvnet/ruflo) | 能力市场 | 135 个角色技能 + 拓扑/共识协调器（叙事大于实现，见文档 04） |
| [agency-agents](https://github.com/msitarzewski/agency-agents) | 角色资产库 | 277 个角色、17 种宿主格式、有 lint 有 CI 的"提示词即代码" |

第二轮（多引擎 + 角色扮演类关键词补充检出）：

| 项目 | 团队形态 | 一句话 |
|---|---|---|
| [paperclip](https://github.com/paperclipai/paperclip) | 公司制 | 角色是组织图节点（reportsTo/skills/预算/心跳），prompt 只有 13 行 |
| [swarm-forge](https://github.com/unclebob/swarm-forge) | 兵团制 | Bob 大叔出品：worktree 隔离 + 宪法分层 + CLI 交接，约束最硬 |
| [software-dev-team-skill](https://github.com/TmxjTmxj/software-dev-team-skill) | 主理人调度 | 5 角色技能包，IS_PASS 门禁 + 4 种工作流 + 3 条反馈回路 |

---

## 四条核心结论

1. **角色拆分有八条路**：拆工序（MetaGPT）、拆权力（edict）、拆上下文（deer-flow）、拆能力（ruflo）、拆岗位说明书（agency-agents）、拆汇报线（paperclip）、拆质量义务（swarm-forge）、拆交付模板（dev-team-skill）。判断优劣的标准是"交接次数"，不是角色数量。

2. **提示词是请求，工具是权限**。5 个项目里可靠的行为边界没有一条写在"请你务必"里，全部落在 `tools=[...]`、`allowAgents`、`disallowed_tools` 上。

3. **Harness 的价值在 loop 之外**。8 个项目都是 `while(true){ LLM → 工具 }`，差异全在：谁能进 loop、能看见什么、能调什么、何时必须停、停下后谁验收。
4. **最强的约束是"物理不可能"**：worktree 隔离（swarm-forge）、组织数据库（paperclip）、准入队列（deer-flow）——能做成物理上做不到的，就不要写成"规则禁止"。

---

## 复现

下面这些命令依赖 `_local/` 里的材料，**克隆本仓库后不会自带**，需要按本节自行采集。

```bash
# 重新校验拓扑图几何（卡片越界 / 重叠 / 文字出界，应为 0 问题）
node _local/scripts/_probe_all.js

# 单独看某一张图（浏览器打开时加参数）
#   file:///.../docs/05-角色拓扑图.html?only=edict

# 重新检索（GitHub Search API，无 token 有速率限制）
python _local/scripts/search_github.py

# 重新生成清单表格
python _local/scripts/mk_table.py

# 重新克隆（8 个样本的浅克隆）
cd _local/repos
git clone --depth 1 https://github.com/FoundationAgents/MetaGPT.git
git clone --depth 1 https://github.com/cft0808/edict.git
git clone --depth 1 https://github.com/bytedance/deer-flow.git
git clone --depth 1 https://github.com/ruvnet/ruflo.git
git clone --depth 1 https://github.com/msitarzewski/agency-agents.git
git clone --depth 1 https://github.com/paperclipai/paperclip.git
git clone --depth 1 https://github.com/unclebob/swarm-forge.git
git clone --depth 1 https://github.com/TmxjTmxj/software-dev-team-skill.git
```

> `_local/team-fwp/` 里的团队契约与四个角色 prompt，是把这 8 个项目的做法落成一支可运行 Agent 团队的产物：
> 8 条协作铁律每条都标注了出处，可直接套到别的 C++ / Python 工程上。
