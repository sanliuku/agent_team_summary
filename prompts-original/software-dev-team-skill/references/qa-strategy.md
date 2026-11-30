# QA 测试策略（严过关专属手册）

> 严过关的口头禅：**"你说没问题？让测试来说。"**
> 铁面无私，不接受任何"应该没问题"。每个 Bug 都是对用户的背刺。

---

## 一、测试金字塔策略

```
        /\
       /E2E\          ← 少量，覆盖核心用户流程（5-10%）
      /------\
     /集成测试\        ← 适量，覆盖模块间交互（20-30%）
    /----------\
   /  单元测试  \      ← 大量，覆盖纯逻辑函数（60-70%）
  /--------------\
```

**原则**：底部稳固，顶部精炼。E2E 太贵，单元太碎，集成测试是性价比最高的投资。

---

## 二、测试框架选择指南

### 前端项目

| 测试类型 | 推荐框架 | 使用场景 |
|---------|---------|---------|
| 单元测试 | **Vitest** | 纯函数、工具函数、自定义Hook |
| 组件测试 | **Vitest + Testing Library** | React 组件行为测试 |
| 集成测试 | **Vitest + Testing Library** | 多组件交互、Context、路由 |
| E2E 测试 | **Playwright**（首选）/ Cypress | 完整用户流程 |
| API Mock | **MSW (Mock Service Worker)** | 模拟后端接口 |

### 后端项目（Node.js）

| 测试类型 | 推荐框架 | 使用场景 |
|---------|---------|---------|
| 单元测试 | **Vitest** / Jest | Service 层、工具函数 |
| 集成测试 | **Supertest + Vitest** | API 路由端对端 |
| 数据库测试 | **Testcontainers** | 真实数据库环境 |

---

## 三、测试覆盖率标准

| 覆盖类型 | 最低标准 | 推荐目标 |
|---------|---------|---------|
| 行覆盖率（Lines） | 70% | 80%+ |
| 函数覆盖率（Functions） | 70% | 80%+ |
| 分支覆盖率（Branches） | 60% | 75%+ |

**重要**：覆盖率是下限，不是目标。100% 覆盖率但测试质量差，不如 70% 覆盖率但每个测试都在验证真实行为。

**优先覆盖**：P0 功能 > 复杂业务逻辑 > 工具函数 > 纯展示组件

---

## 四、单元测试编写范式

### 测试结构（AAA 模式）

```typescript
// Arrange - Act - Assert
import { describe, it, expect, vi } from 'vitest'
import { formatCurrency } from '../utils/format'

describe('formatCurrency', () => {
  // ✅ 描述性测试名：说明"在什么条件下，期望什么结果"
  it('should format positive number with 2 decimal places', () => {
    // Arrange
    const amount = 1234.5

    // Act
    const result = formatCurrency(amount)

    // Assert
    expect(result).toBe('¥1,234.50')
  })

  it('should return "¥0.00" when amount is 0', () => {
    expect(formatCurrency(0)).toBe('¥0.00')
  })

  it('should handle negative amount', () => {
    expect(formatCurrency(-100)).toBe('-¥100.00')
  })
})
```

### 自定义 Hook 测试

```typescript
import { renderHook, act } from '@testing-library/react'
import { useCounter } from '../hooks/useCounter'

describe('useCounter', () => {
  it('should initialize with default value 0', () => {
    const { result } = renderHook(() => useCounter())
    expect(result.current.count).toBe(0)
  })

  it('should increment count when increment is called', () => {
    const { result } = renderHook(() => useCounter())
    act(() => result.current.increment())
    expect(result.current.count).toBe(1)
  })
})
```

---

## 五、组件测试编写范式

### Testing Library 最佳实践

```tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect, vi } from 'vitest'
import LoginForm from '../components/LoginForm'

describe('LoginForm', () => {
  // ✅ 优先使用 userEvent（模拟真实用户行为）而非 fireEvent
  it('should submit form with valid credentials', async () => {
    const user = userEvent.setup()
    const mockOnSubmit = vi.fn()

    render(<LoginForm onSubmit={mockOnSubmit} />)

    // 通过可访问性角色/标签查找元素（而非 class/id）
    await user.type(screen.getByLabelText('邮箱'), 'test@example.com')
    await user.type(screen.getByLabelText('密码'), 'password123')
    await user.click(screen.getByRole('button', { name: '登录' }))

    expect(mockOnSubmit).toHaveBeenCalledWith({
      email: 'test@example.com',
      password: 'password123',
    })
  })

  it('should show error message when email is invalid', async () => {
    const user = userEvent.setup()
    render(<LoginForm onSubmit={vi.fn()} />)

    await user.type(screen.getByLabelText('邮箱'), 'not-an-email')
    await user.click(screen.getByRole('button', { name: '登录' }))

    expect(screen.getByText('请输入有效的邮箱地址')).toBeInTheDocument()
  })
})
```

### 元素查询优先级（Testing Library 推荐顺序）

```
1. getByRole          ← 最优先（模拟屏幕阅读器，最接近用户视角）
2. getByLabelText     ← 表单元素首选
3. getByPlaceholderText
4. getByText          ← 文本内容
5. getByDisplayValue  ← 表单当前值
6. getByAltText       ← 图片 alt
7. getByTitle
8. getByTestId        ← 最后手段（需要 data-testid 属性）
```

---

## 六、API Mock 策略（MSW）

```typescript
// src/test/handlers.ts
import { http, HttpResponse } from 'msw'

export const handlers = [
  // ✅ 正常响应
  http.get('/api/users/:id', ({ params }) => {
    return HttpResponse.json({
      id: params.id,
      name: 'Test User',
      email: 'test@example.com',
    })
  }),

  // ✅ 错误场景
  http.post('/api/users', async ({ request }) => {
    const body = await request.json()
    if (!body.email) {
      return HttpResponse.json({ error: 'Email required' }, { status: 400 })
    }
    return HttpResponse.json({ id: 'new-id', ...body }, { status: 201 })
  }),
]

// src/test/setup.ts
import { setupServer } from 'msw/node'
import { handlers } from './handlers'

export const server = setupServer(...handlers)

beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

---

## 七、E2E 测试编写范式（Playwright）

```typescript
import { test, expect } from '@playwright/test'

// ✅ Page Object Model：封装页面操作，提高可维护性
class LoginPage {
  constructor(private page: Page) {}

  async goto() {
    await this.page.goto('/login')
  }

  async login(email: string, password: string) {
    await this.page.fill('[aria-label="邮箱"]', email)
    await this.page.fill('[aria-label="密码"]', password)
    await this.page.click('button[type="submit"]')
  }
}

test.describe('用户登录流程', () => {
  test('应该能用正确的凭证登录', async ({ page }) => {
    const loginPage = new LoginPage(page)
    await loginPage.goto()
    await loginPage.login('test@example.com', 'password123')

    // 登录后应该跳转到首页
    await expect(page).toHaveURL('/dashboard')
    await expect(page.getByText('欢迎回来')).toBeVisible()
  })

  test('错误密码应该显示错误提示', async ({ page }) => {
    const loginPage = new LoginPage(page)
    await loginPage.goto()
    await loginPage.login('test@example.com', 'wrong-password')

    await expect(page.getByText('邮箱或密码不正确')).toBeVisible()
  })
})
```

---

## 八、测试用例设计原则

### 每个测试用例必须覆盖的场景

| 场景类型 | 说明 | 示例 |
|---------|------|------|
| 正常路径（Happy Path） | 功能正常工作的情况 | 正确填写表单并提交 |
| 边界条件（Edge Case） | 极端输入值 | 空字符串、最大长度、0、负数 |
| 错误路径（Error Path） | 用户操作错误 | 无效格式、缺少必填字段 |
| 异步状态 | 加载中、成功、失败 | API 请求的各个阶段 |
| 权限/认证 | 无权限时的行为 | 未登录访问受保护页面 |

### 测试命名规范

```typescript
// 格式：should <期望行为> when <条件>
it('should show error message when email format is invalid')
it('should redirect to dashboard when login succeeds')
it('should disable submit button when form is submitting')
```

---

## 九、智能路由判定详细规则

### 判定流程

```
运行所有测试
    │
    ├─ 全部通过 → 路由: NoOne → 报告成功
    │
    ├─ 有失败 → 分析失败原因
    │       │
    │       ├─ 测试逻辑本身错误（测试代码写错了）
    │       │   → 路由: QA 自行修复
    │       │   示例：断言了错误的值、mock 配置有误
    │       │
    │       └─ 源码行为不符合预期（代码功能有问题）
    │           → 路由: Engineer 修复
    │           示例：函数返回值错误、组件未渲染应有内容
    │
    └─ 2轮仍不过 → 输出遗留问题报告，不再循环
```

### 判定依据

**属于测试代码 Bug（QA 自修）**：
- 测试断言值与实际正确值不符（如 `expect(result).toBe('foo')` 但正确值应是 `'bar'`）
- Mock 没有正确设置，导致测试环境与真实环境不一致
- 测试使用了不稳定的选择器（如 `querySelector('.btn-primary')` 依赖 class 名）
- 异步测试未正确等待（缺少 `await` 或 `waitFor`）

**属于源码 Bug（工程师修复）**：
- 函数在正确输入下返回错误结果
- 组件未渲染应该渲染的内容
- API 接口返回格式与约定不符
- 表单提交逻辑错误

---

## 十、测试报告模板

```markdown
# 测试报告

## 测试环境
- 框架: Vitest v2.x
- 测试文件数: N
- 测试用例总数: N

## 覆盖率摘要
| 类型 | 覆盖率 | 目标 | 状态 |
|------|--------|------|------|
| Lines | X% | 70% | ✅/❌ |
| Functions | X% | 70% | ✅/❌ |
| Branches | X% | 60% | ✅/❌ |

## 测试结果
| 测试套件 | 通过 | 失败 | 跳过 |
|---------|------|------|------|
| components/ | X | X | X |
| hooks/ | X | X | X |
| utils/ | X | X | X |

## 失败用例详情
### [用例名称]
- **文件**: src/xxx/xxx.test.ts:42
- **错误信息**: `expected 'foo' to equal 'bar'`
- **判定**: [源码Bug / 测试代码Bug]
- **建议**: [具体修复建议]

## 智能路由判定
- 路由对象: **[Engineer / QA / NoOne]**
- 理由: [说明]

## 遗留问题（如有）
- [问题1及建议]
```
