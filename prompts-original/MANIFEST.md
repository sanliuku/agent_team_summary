# MANIFEST · 原始提示词出处

本目录下的所有文件**均从上游仓库原样复制，未做任何修改**（包括编码、空行、注释）。保留上游相对路径，方便用 `文件:行号` 回查。

采集时间：2026-11-30　克隆方式：`git clone --depth 1`

| 项目 | 上游仓库 | Commit | 复制范围 | 文件数 |
|---|---|---|---|---|
| metagpt | `FoundationAgents/MetaGPT` | `11cdf466d042aece04fc6cfd13b28e1a70341b1f`（2026-01-21） | `metagpt/prompts/`、`metagpt/roles/` | 40 |
| edict | `cft0808/edict` | `14a207557719c046af0f993a7bff1cc5a5015b33`（2026-05-06） | `agents/`（12 个 SOUL.md + GLOBAL.md + groups/）、`agents.json` | 16 |
| deer-flow | `bytedance/deer-flow` | `2537dc9c0f013d4340a1248e4a690af7ba18395f`（2026-11-30） | `agents/lead_agent/prompt.py`、`subagents/config.py`、`subagents/builtins/` | 5 |
| ruflo | `ruvnet/ruflo` | `c2f4d419ca9e55b8087421c31e74e928ecf1ebe7`（2026-11-29） | `.agents/skills/`（135 个角色的 SKILL.md）、`v3/agents/*.yaml` | 148 |
| agency-agents | `msitarzewski/agency-agents` | `8ae6164602c95ca78828b148b9052460ee426885`（2026-11-08） | `engineering/`、`testing/`、`product/`、`project-management/`、`divisions.json`、`tools.json` | 90 |
| paperclip | `paperclipai/paperclip` | `629281b1e8a4bae014d682a99aa6cd790508414d`（2026-11-28） | `packages/teams-catalog/`（团队模板）、`rules/`（17 份 .mdc） | 56 |
| swarm-forge | `unclebob/swarm-forge` | `f4f5fbcae0de6f7dcc26e82400334227647cfdb2`（2026-09-04） | `swarmforge/`（constitution + articles + roles + handoff-protocol + scripts） | 51 |
| software-dev-team-skill | `TmxjTmxj/software-dev-team-skill` | `d572f8a15cb8e46d1f88a376717cdcf4bc231c2b`（2026-08-31） | `agents/`（4 角色）、`references/`（3 份规范）、`README.md` | 10 |

---

## 路径映射

### metagpt/（40）

```
prompts-original/metagpt/metagpt/prompts/di/role_zero.py      ← 角色通用系统提示词 + 命令协议
prompts-original/metagpt/metagpt/prompts/di/architect.py      ← 架构师岗位手册 + few-shot
prompts-original/metagpt/metagpt/prompts/di/engineer2.py      ← 工程师（DI 版）岗位手册
prompts-original/metagpt/metagpt/prompts/product_manager.py   ← 产品经理岗位手册（400+ 行）
prompts-original/metagpt/metagpt/roles/role.py                ← PREFIX_TEMPLATE / STATE_TEMPLATE
prompts-original/metagpt/metagpt/roles/{product_manager,architect,project_manager,engineer,qa_engineer}.py
prompts-original/metagpt/metagpt/roles/di/role_zero.py        ← 主循环实现（491 行）
```

对应分析：`docs/02` 第 1 节、`docs/03` 第 1 节、`docs/04` 第 1 节

### edict/（16）

```
prompts-original/edict/agents/GLOBAL.md               ← 全员红线（看板规则、注入防御、标题规范）
prompts-original/edict/agents/groups/sansheng.md      ← 三省共享规则
prompts-original/edict/agents/groups/liubu.md         ← 六部共享规则
prompts-original/edict/agents/taizi/SOUL.md           ← 太子：消息分拣
prompts-original/edict/agents/zhongshu/SOUL.md        ← 中书省：起草方案
prompts-original/edict/agents/menxia/SOUL.md          ← 门下省：四维审议
prompts-original/edict/agents/shangshu/SOUL.md        ← 尚书省：派发六部
prompts-original/edict/agents/{bingbu,gongbu,hubu,libu,xingbu,libu_hr}/SOUL.md
prompts-original/edict/agents/{zaochao,qintianjian}/SOUL.md
prompts-original/edict/agents.json                    ← subagent 拓扑白名单
```

⚠️ 注意：`bingbu`（兵部）SOUL 写的是"功能开发/架构设计"，`gongbu`（工部）写的是"基础设施/部署运维"，
而 `shangshu/SOUL.md` 的派发表正好相反。这是上游的真实缺陷，分析见 `docs/02` 第 2.5 节。

### deer-flow/（5）

```
prompts-original/deer-flow/lead_agent/prompt.py        ← SYSTEM_PROMPT_TEMPLATE（20+ 槽位）+ 条件渲染
prompts-original/deer-flow/subagents/config.py         ← SubagentConfig 数据类（工具/预算/技能）
prompts-original/deer-flow/subagents/builtins/general_purpose.py
prompts-original/deer-flow/subagents/builtins/bash_agent.py
```

### ruflo/（148）

```
prompts-original/ruflo/skills/agent-*/SKILL.md         ← 135 个角色，frontmatter 含 capabilities + hooks
prompts-original/ruflo/v3-agents/{architect,coder,reviewer,security-architect,tester}.yaml
```

### agency-agents/（90）

```
prompts-original/agency-agents/engineering/*.md        ← 66 个工程角色
prompts-original/agency-agents/testing/*.md            ← 9 个测试角色
prompts-original/agency-agents/product/*.md            ← 6 个产品角色
prompts-original/agency-agents/project-management/*.md ← 7 个项目管理角色
prompts-original/agency-agents/divisions.json          ← 18 个分部的元数据
prompts-original/agency-agents/tools.json              ← 17 个目标宿主的转换契约
```

`agency-agents` 其余分部（marketing/sales/design/security/gis/…）未复制，因为与"代码开发"无关；
需要时从 `repos/agency-agents/` 直接取。

---

## 第二轮新增（多引擎检索补检）

### paperclip/（56）

```
prompts-original/paperclip/teams-catalog/catalog/bundled/software-development/product-engineering/
  TEAM.md                                  ← 团队定义（manager / includes / requiredSkills）
  .paperclip.yaml                          ← 权限位（canCreateAgents）
  agents/{cto,senior-coder,qa}/AGENTS.md   ← 角色（11-13 行）
  projects/product-engineering/PROJECT.md
  projects/product-engineering/tasks/*/TASK.md
prompts-original/paperclip/teams-catalog/catalog/bundled/company-defaults/core-exec-team/
  agents/{ceo,cto,qa}/AGENTS.md
prompts-original/paperclip/teams-catalog/catalog/bundled/product/product-design/
prompts-original/paperclip/rules/*.mdc      ← 17 份路径级规则（globs 作用域）
```

### swarm-forge/（51）

```
prompts-original/swarm-forge/swarmforge/constitution.prompt          ← 2 行"指针式"prompt
prompts-original/swarm-forge/swarmforge/constitution/articles/
  workflow.prompt     ← worktree 纪律 / commit 署名 / 失败条件
  engineering.prompt  ← CRAP / 变异 / DRY / 验收流水线
  handoffs.prompt     ← 交接协议（git_handoff / note）
prompts-original/swarm-forge/swarmforge/roles/lieutenant.prompt       ← 唯一在 main 的角色（且豁免宪法）
prompts-original/swarm-forge/swarmforge/handoff-protocol.md           ← 606 行协议说明
prompts-original/swarm-forge/swarmforge/scripts/                      ← CLI 工具（交接/看板/质量）
```

> 注：two-pack / four-pack / six-pack 的角色 prompt 在上游的**其他分支**（`two-pack`、`four-pack`、`six-pack`），
> main 分支只含 lieutenant。需要时 `git clone -b six-pack --depth 1 https://github.com/unclebob/swarm-forge.git`。

### software-dev-team-skill/（10）

```
prompts-original/software-dev-team-skill/agents/
  software-product-manager.md   ← 许清楚（80 行）
  software-architect.md         ← 高见远（80 行）
  software-engineer.md          ← 寇豆码（63 行）
  software-qa-engineer.md       ← 严过关（87 行）
prompts-original/software-dev-team-skill/references/
  engineering-standards.md (314) / project-scaffolding.md (392) / qa-strategy.md (350)
  team-roles.md (255) / workflow-routing.md (254)
prompts-original/software-dev-team-skill/README.md
```
