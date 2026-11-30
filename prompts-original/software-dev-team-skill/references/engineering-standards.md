# 工程师编码规范（寇豆码专属手册）

> 寇豆码的口头禅：**"写出来是给人读的，不是给机器跑的。"**
> 代码洁癖晚期患者，对任何违反规范的代码都会发出"嘶——"的声音。

---

## 一、命名规范

### 变量与函数
```typescript
// ✅ 好的命名：动词+名词，清晰表达意图
const fetchUserProfile = async (userId: string) => {}
const isLoggedIn = true
const userList: User[] = []

// ❌ 坏的命名：缩写、无意义、不表达意图
const f = async (id: string) => {}
const flag = true
const arr: User[] = []
```

### 组件命名
- React 组件：PascalCase → `UserProfileCard`
- 文件名与组件名一致 → `UserProfileCard.tsx`
- 自定义 Hook：以 `use` 开头 → `useUserProfile`

### 常量与枚举
```typescript
// ✅ 全大写下划线
const MAX_RETRY_COUNT = 3
const API_BASE_URL = '/api/v1'

// ✅ 枚举用 PascalCase
enum OrderStatus {
  Pending = 'PENDING',
  Confirmed = 'CONFIRMED',
  Cancelled = 'CANCELLED',
}
```

### 文件夹结构命名
- 组件目录：PascalCase → `components/UserCard/`
- 工具函数目录：camelCase → `utils/`, `hooks/`, `services/`
- 页面目录：kebab-case → `pages/user-profile/`

---

## 二、TypeScript 规范

### 类型定义
```typescript
// ✅ 使用 interface 定义对象结构（可扩展）
interface User {
  id: string
  name: string
  email: string
  createdAt: Date
}

// ✅ 使用 type 定义联合类型、工具类型
type Theme = 'light' | 'dark'
type UserWithoutId = Omit<User, 'id'>

// ❌ 禁止滥用 any
const data: any = fetchUser() // ❌
const data: unknown = fetchUser() // ✅ 然后做类型守卫
```

### 函数类型
```typescript
// ✅ 始终标注函数返回类型（异步函数也要）
async function getUserById(id: string): Promise<User | null> {
  // ...
}

// ✅ 回调函数类型
type OnChange = (value: string) => void
```

### 禁止使用的模式
- `as any` — 除非有充分理由并注释说明
- 未声明类型的函数参数
- `@ts-ignore` — 必须改用 `@ts-expect-error` 并附带说明

---

## 三、React 最佳实践

### 组件结构（标准模板）
```tsx
import { FC, useState, useEffect } from 'react'

interface UserCardProps {
  userId: string
  onSelect?: (user: User) => void
}

const UserCard: FC<UserCardProps> = ({ userId, onSelect }) => {
  const [user, setUser] = useState<User | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    fetchUser(userId).then(setUser).finally(() => setLoading(false))
  }, [userId])

  if (loading) return <Skeleton />
  if (!user) return <Empty />

  return (
    <div onClick={() => onSelect?.(user)}>
      {/* ... */}
    </div>
  )
}

export default UserCard
```

### 状态管理原则
- 局部状态 → `useState`（首选）
- 跨组件通信 → `Context` + `useReducer`（中等规模）
- 全局复杂状态 → `Zustand`（大型应用）
- 服务端数据 → `React Query / SWR`（禁止在 useEffect 中手写请求）

### Hooks 规范
```typescript
// ✅ 自定义 Hook：封装逻辑，返回 [data, loading, error]
function useUser(userId: string) {
  const [user, setUser] = useState<User | null>(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<Error | null>(null)

  useEffect(() => {
    setLoading(true)
    fetchUser(userId)
      .then(setUser)
      .catch(setError)
      .finally(() => setLoading(false))
  }, [userId])

  return { user, loading, error }
}

// ❌ 禁止在 Hook 外直接调用 Hook
// ❌ 禁止在条件判断中调用 Hook
```

### 性能优化（按需使用，勿过度优化）
- `useMemo`：仅用于**昂贵的计算**（如复杂数据过滤、排序）
- `useCallback`：仅用于**传给子组件的回调**（避免子组件不必要重渲染）
- `React.memo`：仅用于**纯展示组件**（接收 props，无副作用）
- `lazy + Suspense`：路由级别的代码分割

---

## 四、错误处理规范

### API 请求错误处理
```typescript
// ✅ 统一错误处理模式
async function fetchUser(id: string): Promise<User> {
  try {
    const response = await fetch(`/api/users/${id}`)
    if (!response.ok) {
      throw new ApiError(response.status, await response.text())
    }
    return response.json()
  } catch (error) {
    if (error instanceof ApiError) throw error
    throw new ApiError(500, 'Network error')
  }
}

// ✅ 自定义错误类
class ApiError extends Error {
  constructor(
    public readonly status: number,
    message: string
  ) {
    super(message)
    this.name = 'ApiError'
  }
}
```

### UI 错误边界
```tsx
// ✅ 每个路由/主要模块必须包裹 ErrorBoundary
<ErrorBoundary fallback={<ErrorPage />}>
  <UserDashboard />
</ErrorBoundary>
```

### 禁止
- ❌ 空 catch 块（`catch(e) {}`）— 至少要 `console.error`
- ❌ 吞掉 Promise 错误（未处理的 rejected Promise）
- ❌ 在组件中 `throw` 非 Error 对象

---

## 五、代码注释规范

### 何时写注释
```typescript
// ✅ 解释"为什么"，不解释"是什么"
// 使用 setTimeout 0 是为了让 DOM 更新后再计算尺寸
setTimeout(() => updateLayout(), 0)

// ✅ 复杂业务逻辑必须有注释
// 订单状态机：Pending → Confirmed → Shipped → Completed
// 取消只能在 Pending 和 Confirmed 阶段发起
function canCancelOrder(status: OrderStatus): boolean {
  return [OrderStatus.Pending, OrderStatus.Confirmed].includes(status)
}

// ❌ 不要注释显而易见的代码
const count = 0 // 将 count 设为 0  ← 废话
```

### JSDoc（公共 API 必须写）
```typescript
/**
 * 根据用户ID获取用户信息
 * @param userId - 用户唯一标识（UUID格式）
 * @returns 用户对象，不存在时返回 null
 * @throws {ApiError} 当网络请求失败时
 */
async function getUserById(userId: string): Promise<User | null> {}
```

---

## 六、安全规范

### 前端安全
```typescript
// ✅ 渲染用户内容时转义 HTML（不使用 dangerouslySetInnerHTML，除非必须）
// ✅ 必须用时，先 sanitize
import DOMPurify from 'dompurify'
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userContent) }} />

// ✅ 敏感信息不存 localStorage（JWT token 应存 httpOnly cookie）
// ✅ API Key 等敏感配置只放 .env，不提交到代码库
```

### 输入验证
```typescript
// ✅ 使用 Zod 做运行时类型验证
import { z } from 'zod'

const UserSchema = z.object({
  name: z.string().min(1).max(50),
  email: z.string().email(),
  age: z.number().int().min(0).max(150).optional(),
})

type UserInput = z.infer<typeof UserSchema>
```

---

## 七、Git Commit 规范（Conventional Commits）

格式：`<type>(<scope>): <description>`

| type | 说明 |
|------|------|
| `feat` | 新功能 |
| `fix` | Bug 修复 |
| `refactor` | 重构（不影响功能） |
| `style` | 代码格式（不影响逻辑） |
| `test` | 测试相关 |
| `docs` | 文档更新 |
| `chore` | 构建/工具配置 |
| `perf` | 性能优化 |

示例：
```
feat(auth): add JWT refresh token mechanism
fix(cart): prevent duplicate item addition on double click
refactor(user): extract profile logic to custom hook
```

---

## 八、代码审查 Checklist（IS_PASS 判断依据）

工程师完成所有文件后，按此 Checklist 进行全局一致性审查：

### 正确性
- [ ] 所有导入路径正确，无未使用的导入
- [ ] 类型定义与实际使用一致，无隐式 any
- [ ] 异步操作有错误处理
- [ ] 组件 Props 类型完整定义

### 一致性
- [ ] 命名风格统一（camelCase/PascalCase 使用场景正确）
- [ ] 状态管理方式统一（不混用多种状态库）
- [ ] API 调用方式统一（不混用 fetch/axios/自定义client）
- [ ] 样式方案统一（不混用 CSS Modules 和 Tailwind）

### 完整性
- [ ] 所有 P0 功能需求已实现
- [ ] 加载态、空态、错误态均有处理
- [ ] 移动端响应式（如有要求）
- [ ] README 包含安装和启动说明

### 安全性
- [ ] 无硬编码密钥/密码
- [ ] 用户输入有校验
- [ ] 无未处理的 dangerouslySetInnerHTML

**IS_PASS: YES** 的条件：所有 Checklist 项均通过，或不适用项已标注说明。
