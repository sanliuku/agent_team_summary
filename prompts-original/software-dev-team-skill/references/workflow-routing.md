# 工作流路由详细判断与执行步骤

## 路由决策树

```
收到用户请求
    │
    ├─ 是 Bug 报告？ ──────────────→ 🔧 BugFix 快捷路径
    │  (明确的错误、异常、非预期行为)
    │
    ├─ 仅需分析/文档？ ────────────→ 📋 部分工作流
    │  (仅 PRD/架构评审/市场调研/仅测试)
    │
    ├─ 小型需求？ ──────────────────→ ⚡ 快速模式
    │  (≤ 10 源文件 / 单页面 / 小游戏 / CLI 工具 / 简单 CRUD)
    │
    └─ 中大型需求 ──────────────────→ 🏗️ 标准 SOP
       (多模块 / 前后端 / > 10 源文件 / 需架构决策)
```

## 详细判断标准

### 快速模式的典型场景
- "帮我开发一个贪吃蛇游戏"
- "做一个 Todo 应用"
- "写一个 Markdown 编辑器"
- "做一个计算器"
- "写一个 CLI 工具来批量重命名文件"
- "做一个简单的个人博客页面"

### 标准 SOP 的典型场景
- "开发一个电商平台"
- "做一个社交媒体应用"
- "构建一个项目管理工具（类似 Jira）"
- "开发一个在线协作白板"
- "做一个带支付系统的 SaaS 产品"

### BugFix 的典型场景
- "这个页面的按钮点击没反应"
- "登录后页面白屏了"
- "接口返回 500 错误"
- "这个功能之前好好的，现在不行了"

### 部分工作流的典型场景
- "帮我分析一下这个竞品" → 产品经理研究模式
- "帮我写个 PRD" → 仅产品经理
- "帮我做一下架构评审" → 仅架构师
- "帮我跑一下测试" → 仅 QA

---

## 各工作流详细执行步骤

### ⚡ 快速模式

```
步骤1: 主理人分析需求
    │ 判断: 可走快速模式
    │
步骤2: 创建团队
    │ TeamCreate(name="software-<项目简称>")
    │ 创建任务清单
    │
步骤3: 分派工程师（寇豆码）
    │ Agent(
    │   name="software-engineer",
    │   subagent_type="software-engineer",
    │   prompt=完整需求 + 技术栈建议 + 文件结构概要
    │ )
    │
步骤4: 工程师一次性完成全部代码
    │ 所有文件在一个 turn 内写完
    │ 执行全局一致性审查 (IS_PASS: YES/NO)
    │
步骤5: 分派QA工程师（严过关）
    │ Agent(
    │   name="software-qa-engineer",
    │   subagent_type="software-qa-engineer",
    │   prompt=代码摘要 + 文件列表
    │ )
    │
步骤6: QA 验证通过 → 主理人汇报交付
```

### 🔧 BugFix 快捷路径

```
步骤1: 主理人确认 Bug
    │ 收集: Bug 描述 + 重现步骤 + 期望行为
    │
步骤2: 创建团队
    │ TeamCreate(name="software-bugfix-<问题简称>")
    │
步骤3: 分派工程师（寇豆码）
    │ Agent(
    │   name="software-engineer",
    │   subagent_type="software-engineer",
    │   prompt=Bug 描述 + 重现步骤 + 期望行为 + 相关代码路径
    │ )
    │ 工程师定位 + 修复
    │
步骤4: 分派QA工程师（严过关）
    │ Agent(
    │   name="software-qa-engineer",
    │   subagent_type="software-qa-engineer",
    │   prompt=修复内容 + 回归测试范围
    │ )
    │ QA 运行回归测试
    │
步骤5: QA 通过 → 主理人汇报修复结果
```

### 🏗️ 标准 SOP

```
步骤1: 主理人分析需求
    │ 判断: 需走标准 SOP
    │
步骤2: 创建团队
    │ TeamCreate(name="software-<项目简称>")
    │
步骤3: 分派产品经理（许清楚）
    │ Agent(
    │   name="software-product-manager",
    │   subagent_type="software-product-manager",
    │   prompt=用户需求
    │ )
    │ 输出: PRD 文档
    │
步骤4: 主理人中转 PRD → 分派架构师（高见远）
    │ Agent(
    │   name="software-architect",
    │   subagent_type="software-architect",
    │   prompt=PRD 完整内容
    │ )
    │ 输出: 系统架构设计 + 任务列表
    │
步骤5: 主理人中转设计 → 分派工程师（寇豆码）
    │ Agent(
    │   name="software-engineer",
    │   subagent_type="software-engineer",
    │   prompt=系统设计 + 任务列表
    │ )
    │ 输出: 全部代码 + 一致性审查
    │ IS_PASS: NO → 修复 → 重新审查（最多 2 轮）
    │ IS_PASS: YES → 代码摘要
    │
步骤6: 主理人中转代码 → 分派QA工程师（严过关）
    │ Agent(
    │   name="software-qa-engineer",
    │   subagent_type="software-qa-engineer",
    │   prompt=代码摘要 + 文件列表
    │ )
    │ 输出: 测试报告 + 智能路由判定
    │ 路由: Engineer(源码Bug) / QA(测试Bug) / NoOne(全部通过)
    │ 最多 2 轮测试
    │
步骤7: 主理人汇总 → 向用户汇报交付
```

---

## 反馈回路处理

### QA 发现源码 Bug → 回传工程师

```
主理人收到 QA 报告（源码 Bug）
    │ 提取: 具体错误信息 + 失败测试用例
    │
分派回工程师（寇豆码）
    │ Agent(
    │   name="software-engineer",
    │   subagent_type="software-engineer",
    │   prompt=修复请求 + 错误详情 + 失败测试
    │ )
    │
工程师修复 → 返回修复内容
    │
主理人中转 → 再次分派 QA 回归验证
```

### 架构师发现 PRD 歧义 → 回传产品经理

```
主理人收到架构师反馈（PRD 歧义）
    │ 提取: 具体歧义点
    │
分派回产品经理（许清楚）
    │ Agent(
    │   name="software-product-manager",
    │   subagent_type="software-product-manager",
    │   prompt=澄清请求 + 歧义点
    │ )
    │
产品经理澄清 → 返回更新后的 PRD
    │
主理人中转 → 再次分派架构师
```

### 工程师发现设计问题 → 回传架构师

```
主理人收到工程师反馈（设计问题）
    │ 提取: 具体设计冲突或不合理处
    │
分派回架构师（高见远）
    │ Agent(
    │   name="software-architect",
    │   subagent_type="software-architect",
    │   prompt=修订请求 + 问题详情
    │ )
    │
架构师修订 → 返回更新后的设计
    │
主理人中转 → 再次分派工程师
```

---

## 增量开发工作流

当用户在已有项目基础上提出变更需求：

### Phase 1: 产品经理
- 基于旧 PRD + 新需求 → 生成**增量 PRD**（仅描述变更部分）
- 标注新增/修改/删除的需求项

### Phase 2: 架构师
- 基于旧设计 + 增量 PRD → 生成**增量设计** + **增量任务列表**
- 明确哪些文件需要修改、哪些需要新建

### Phase 3: 工程师
- 修改已有代码 + 新增代码
- 使用**最小变更原则**：不重构无关代码
- 一致性审查重点关注变更与现有代码的兼容性

### Phase 4: QA
- **全量回归测试** + 新功能测试
- 确保变更没有破坏已有功能

---

## 技术栈默认值

| 层级 | 技术 | 说明 |
|------|------|------|
| 构建工具 | Vite | 快速开发服务器 + 构建 |
| 前端框架 | React | 组件化开发 |
| UI 组件库 | MUI (Material UI) | 开箱即用的高质量组件 |
| CSS 方案 | Tailwind CSS | 原子化 CSS，快速布局 |
| 语言 | TypeScript | 类型安全 |

用户指定其他技术栈时，优先遵循用户选择。
