<div align="center">

# 🤖 Software Dev Team · 软件开发团队

**让 AI 编程助手变成一支有章法、有灵魂的虚拟开发团队 —— 一套基于 SOP 的多智能体协作技能包**

> An AI-agent "software development team" SOP skill pack for Claude Code / workbuddy.
> Turn your AI coding assistant into a disciplined virtual team: PM, Architect, Engineer & QA.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Version](https://img.shields.io/badge/版本-v2.0-2ea44f)
[![Skill Format](https://img.shields.io/badge/格式-SKILL.md-8A2BE2)](SKILL.md)
![Language](https://img.shields.io/badge/语言-中文/English-007ec6)

</div>

---

## 📖 简介

`software-dev-team` 是一个运行在 **Claude Code / workbuddy** 上的技能包（Skill Pack），把一次软件开发请求拆解成一支虚拟团队的分工协作：

> **核心理念：代码不是一个人写的，是 SOP 产出的团队成果。**

不需要一个人扛下所有 —— 产品经理写 PRD、架构师做设计、工程师写代码、QA 工程师把质量关，主理人负责调度与中转。每个成员都有鲜明的"人设"、独立的职责边界和严格的输出模板，让多智能体协作**有章法、可复现、质量可控**。

## ✨ 特性

- 🎭 **五位成员、五个人设**：谐音梗角色名（齐活林/许清楚/高见远/寇豆码/严过关），性格标签让每个 Agent 的输出风格稳定可预期
- 🚦 **四种工作流路由**：⚡ 快速模式（小需求）｜🔧 BugFix 快捷路径（修 Bug）｜🏗️ 标准 SOP（大项目）｜📋 部分工作流（仅 PRD/架构评审/测试）
- 🧭 **需求澄清机制**：最多追问 2 轮、单次不超过 3 个问题，不把用户变成需求文档
- 🔁 **反馈回路**：QA 发现源码 Bug 回传工程师、架构师发现 PRD 歧义回传产品经理、工程师发现设计问题回传架构师
- ✅ **IS_PASS 质量门禁**：工程师必须通过全局一致性审查（IS_PASS: YES）才能把代码交给 QA
- 📐 **工业级参考规范**：编码规范、项目脚手架模板、测试策略三大参考文档
- 🔨 **增量开发支持**：旧项目新需求走增量 PRD / 增量设计 / 最小变更 / 全量回归
- 🧩 **部分工作流**：可以只让 PM 写 PRD、只让架构师评审、只让 QA 跑测试

## 🎭 团队成员

| 角色 | 姓名 | Agent ID | 职责 | 性格标签 |
|------|------|----------|------|----------|
| 主理人 | 齐活林(Qi) · 交付总监 | _主 Agent 自身_ | 调度、中转、把控全局 | 八面玲珑、铁面无私 |
| 产品经理 | 许清楚(Xu) · 产品经理 | `software-product-manager` | PRD、需求分析、竞品研究 | 吹毛求疵、用户至上 |
| 架构师 | 高见远(Gao) · 架构师 | `software-architect` | 系统设计、任务分解 | 高屋建瓴、面面俱到 |
| 工程师 | 寇豆码(Kou) · 工程师 | `software-engineer` | 代码实现、一致性审查 | 码字如飞、洁癖晚期 |
| QA工程师 | 严过关(Yan) · QA工程师 | `software-qa-engineer` | 测试验证、质量把关 | 铁面无私、不放过一个Bug |

> **名字的梗**：齐活林 = 齐活(搞定) + 林(零缺陷)；许清楚 = 许(需)求清楚；高见远 = 高瞻远瞩；
> 寇豆码 = 扣(code)码；严过关 = 严格过关。谐星天团，名不虚传。

## 🚦 工作流

```
收到用户请求
    │
    ├─ 是 Bug 报告？ ──────────────→ 🔧 BugFix 快捷路径
    │
    ├─ 仅需分析/文档？ ────────────→ 📋 部分工作流
    │
    ├─ 小型需求？ ──────────────────→ ⚡ 快速模式
    │  (≤ 10 源文件 / 单页面 / 小游戏 / CLI 工具)
    │
    └─ 中大型需求 ──────────────────→ 🏗️ 标准 SOP
       (多模块 / 前后端 / > 10 源文件)
```

### ⚡ 快速模式（大多数需求的首选）

```
用户需求 → TeamCreate → 工程师(一次性完成全部代码) → QA(验证) → 交付
```

### 🔧 BugFix 快捷路径

```
Bug报告 → TeamCreate → 工程师(先读懂代码再修复) → QA(回归测试) → 交付
```

### 🏗️ 标准 SOP（中大型需求）

```
用户需求 → 产品经理(PRD) → 架构师(系统设计+任务分解) → 工程师(代码实现) → QA(测试验证) → 交付
```

> **判断原则**：宁选快速模式，不选过重流程 —— 大多数需求都应该走快速模式，只有涉及多模块交互、微服务、需要架构决策的项目才走标准 SOP。

## 🚀 快速开始

### 环境要求

| 依赖 | 说明 |
|------|------|
| Claude Code / workbuddy | 支持 `SKILL.md` 技能格式与子 Agent 编排的 AI 编程助手 |
| 4 个成员 Agent | 本仓库 `agents/` 目录已提供定义文件，需安装到对应目录 |

### 安装（以 Claude Code 为例）

**1. 安装技能**（SKILL.md + references/）

```bash
# 方式一：直接克隆仓库
git clone https://github.com/TmxjTmxj/software-dev-team-skill.git

# 方式二：手动下载并解压
# 将仓库根目录复制到全局技能目录：
#   ~/.claude/skills/software-dev-team/
#   （Windows: C:\Users\<用户名>\.claude\skills\software-dev-team\）
```

目录结构要求：

```
.claude/skills/software-dev-team/
├── SKILL.md
└── references/          # 5 个参考文档（必需）
```

**2. 安装成员 Agent**

```bash
# 将 agents/ 下的 4 个文件复制到：
#   ~/.claude/agents/
#   （Windows: C:\Users\<用户名>\.claude\agents\）
```

**3. 验证安装**

在新会话中向 Claude 说：*"帮我开发一个 Todo 应用"*

如果看到团队成员（许清楚/高见远/寇豆码/严过关）依次被调度，说明安装成功。🎉

### workbuddy 用户

将对应目录改为 `~/.workbuddy/skills/software-dev-team/` 与 `~/.workbuddy/agents/`，其余步骤相同。

## 📁 项目结构

```
software-dev-team-skill/
├── SKILL.md                              # 技能主文件：团队介绍、工作流路由、协作铁律
├── references/
│   ├── team-roles.md                     # 成员角色详情与输出模板
│   ├── workflow-routing.md               # 工作流路由决策树与执行步骤（含反馈回路）
│   ├── engineering-standards.md          # 工程师编码规范（命名/TS/React/安全/Commit）
│   ├── project-scaffolding.md            # 项目脚手架模板（目录结构/配置文件）
│   └── qa-strategy.md                    # QA 测试策略（框架/覆盖率/用例范式）
└── agents/
    ├── software-product-manager.md       # 产品经理 Agent 定义
    ├── software-architect.md             # 架构师 Agent 定义
    ├── software-engineer.md              # 工程师 Agent 定义
    └── software-qa-engineer.md           # QA 工程师 Agent 定义
```

## 💬 使用示例

| 你说的话 | 走什么流程 |
|---------|-----------|
| "帮我做一个贪吃蛇游戏" | ⚡ 快速模式 |
| "帮我开发一个电商平台" | 🏗️ 标准 SOP（PM → 架构师 → 工程师 → QA） |
| "登录后页面白屏了，帮我看看" | 🔧 BugFix 快捷路径 |
| "帮我写个 PRD" | 📋 仅产品经理 |
| "帮我做一下架构评审" | 📋 仅架构师 |
| "在已有的项目里加一个导出功能" | 🔨 增量开发流程 |

## 🧠 工作原理

- **主理人编排**：主理人（主 Agent）负责需求澄清、工作流路由、创建团队（TeamCreate）、按阶段分派成员
- **强制中转**：所有跨成员信息流必须经主理人中转，成员之间禁止直连，保证上下文完整传递
- **人设约束**：每位成员有独立的性格标签和输出模板，产出格式稳定、质量门禁明确
- **智能路由判定**：测试失败时自动判定归属 —— 源码 Bug 回工程师、测试代码 Bug 由 QA 自修

## ❓ FAQ

**Q：没有安装 4 个成员 Agent 能用吗？**
不能。SKILL.md 通过 `subagent_type` 调度这 4 个 Agent，它们是技能运行的前提，本仓库 `agents/` 已提供定义文件。

**Q：能用 GPT / Gemini 等模型吗？**
成员 Agent 使用所在环境默认模型。技能本身与模型无关，只依赖宿主平台的 Agent 编排能力。

**Q：为什么默认技术栈是 MUI + Tailwind CSS？**
参考 `references/workflow-routing.md` 中的默认值。用户指定技术栈时，以用户选择为准。

**Q：测试 2 轮不过会怎样？**
输出遗留问题报告并如实告知用户，不无限循环（详见 `references/qa-strategy.md`）。

## 🤝 贡献

欢迎提交 Issue 和 PR！建议遵循 [Conventional Commits](https://www.conventionalcommits.org/) 规范提交：

```
feat(agent): add reviewer role
fix(routing): correct BugFix routing condition
docs: update install guide
```

## 📄 许可证

[MIT](LICENSE) © 2026 [TmxjTmxj](https://github.com/TmxjTmxj)
