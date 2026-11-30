# 项目脚手架模板（高见远钦定标准）

> 高见远的口头禅：**"项目结构乱，代码必然烂。"**
> 目录结构是架构的第一张名片。

---

## 一、前端项目标准目录结构（Vite + React + TypeScript）

```
<project-name>/
├── public/                     # 静态资源（不经过构建处理）
│   └── favicon.ico
├── src/
│   ├── assets/                 # 图片、字体等静态资源
│   ├── components/             # 通用 UI 组件
│   │   └── Button/
│   │       ├── Button.tsx
│   │       ├── Button.test.tsx
│   │       └── index.ts        # 统一导出
│   ├── hooks/                  # 自定义 React Hooks
│   │   └── useUser.ts
│   ├── pages/                  # 页面级组件（对应路由）
│   │   ├── home/
│   │   │   └── HomePage.tsx
│   │   └── user/
│   │       └── UserPage.tsx
│   ├── services/               # API 请求层（与后端通信）
│   │   ├── api.ts              # axios/fetch 实例配置
│   │   └── userService.ts
│   ├── stores/                 # 全局状态（Zustand / Context）
│   │   └── userStore.ts
│   ├── types/                  # 全局 TypeScript 类型定义
│   │   ├── api.ts              # API 响应类型
│   │   └── models.ts           # 业务模型类型
│   ├── utils/                  # 纯函数工具库
│   │   ├── format.ts           # 日期、数字格式化
│   │   └── validation.ts       # 输入校验
│   ├── constants/              # 常量定义
│   │   └── routes.ts
│   ├── App.tsx                 # 根组件（路由配置）
│   ├── main.tsx                # 入口文件
│   └── vite-env.d.ts
├── docs/                       # 项目文档
│   ├── prd.md                  # PRD（由产品经理输出）
│   ├── architecture.md         # 架构设计（由架构师输出）
│   └── test-report.md          # 测试报告（由QA输出）
├── .env.example                # 环境变量示例（提交到代码库）
├── .env.local                  # 本地环境变量（加入 .gitignore）
├── .gitignore
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

---

## 二、全栈项目目录结构（Next.js）

```
<project-name>/
├── app/                        # App Router（Next.js 13+）
│   ├── (auth)/                 # 路由分组（不影响 URL）
│   │   ├── login/
│   │   │   └── page.tsx
│   │   └── register/
│   │       └── page.tsx
│   ├── api/                    # API Routes
│   │   └── users/
│   │       └── route.ts
│   ├── globals.css
│   └── layout.tsx
├── components/                 # 通用组件（同上）
├── lib/                        # 服务端工具库
│   ├── db.ts                   # 数据库连接
│   ├── auth.ts                 # 认证配置
│   └── utils.ts
├── prisma/                     # 数据库 Schema（如用 Prisma）
│   └── schema.prisma
├── types/
├── public/
├── .env.example
├── .env.local
├── next.config.js
├── package.json
├── tsconfig.json
└── README.md
```

---

## 三、纯后端 API 项目目录结构（Express + TypeScript）

```
<project-name>/
├── src/
│   ├── routes/                 # 路由定义（仅路由，不含业务逻辑）
│   │   ├── index.ts            # 路由汇总
│   │   └── userRoutes.ts
│   ├── controllers/            # 请求处理（调用 service，返回响应）
│   │   └── userController.ts
│   ├── services/               # 业务逻辑层（核心）
│   │   └── userService.ts
│   ├── repositories/           # 数据访问层（数据库操作）
│   │   └── userRepository.ts
│   ├── models/                 # 数据模型（ORM 模型 / 类型定义）
│   │   └── User.ts
│   ├── middlewares/            # 中间件（认证、日志、错误处理）
│   │   ├── auth.ts
│   │   ├── errorHandler.ts
│   │   └── requestLogger.ts
│   ├── validators/             # 请求参数校验（Zod Schema）
│   │   └── userValidator.ts
│   ├── config/                 # 配置文件
│   │   └── index.ts
│   ├── utils/
│   └── app.ts                  # Express 实例配置
│   └── server.ts               # 启动入口
├── tests/
├── .env.example
├── .env.local
├── package.json
├── tsconfig.json
└── README.md
```

---

## 四、package.json 标准配置

```json
{
  "name": "<project-name>",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:coverage": "vitest --coverage",
    "lint": "eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0",
    "format": "prettier --write .",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-router-dom": "^6.26.0",
    "@mui/material": "^5.16.0",
    "@emotion/react": "^11.13.0",
    "@emotion/styled": "^11.13.0",
    "zustand": "^4.5.0",
    "zod": "^3.23.0",
    "axios": "^1.7.0"
  },
  "devDependencies": {
    "@types/react": "^18.3.0",
    "@types/react-dom": "^18.3.0",
    "@vitejs/plugin-react": "^4.3.0",
    "typescript": "^5.5.0",
    "vite": "^5.4.0",
    "tailwindcss": "^3.4.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0",
    "vitest": "^2.0.0",
    "@testing-library/react": "^16.0.0",
    "@testing-library/user-event": "^14.5.0",
    "@testing-library/jest-dom": "^6.4.0",
    "eslint": "^9.0.0",
    "prettier": "^3.3.0"
  }
}
```

---

## 五、tsconfig.json 推荐配置

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

---

## 六、vite.config.ts 推荐配置

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import path from 'path'

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
  server: {
    port: 3000,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
      },
    },
  },
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts',
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      thresholds: {
        lines: 70,
        functions: 70,
        branches: 70,
      },
    },
  },
})
```

---

## 七、.env 管理规范

### .env.example（提交到代码库，不含真实值）
```bash
# API Configuration
VITE_API_BASE_URL=http://localhost:8080
VITE_APP_NAME=MyApp

# Authentication
VITE_AUTH_DOMAIN=
VITE_AUTH_CLIENT_ID=

# Feature Flags
VITE_ENABLE_ANALYTICS=false
```

### .env.local（本地使用，加入 .gitignore）
```bash
VITE_API_BASE_URL=http://localhost:8080
VITE_APP_NAME=MyApp (Dev)
```

### 环境变量访问（Vite）
```typescript
// ✅ 通过 import.meta.env 访问（Vite 注入）
const apiUrl = import.meta.env.VITE_API_BASE_URL

// ✅ 统一在 config/index.ts 中导出
export const config = {
  apiBaseUrl: import.meta.env.VITE_API_BASE_URL as string,
  appName: import.meta.env.VITE_APP_NAME as string,
}
```

---

## 八、README.md 基础模板

```markdown
# <项目名称>

<一句话描述项目是什么>

## 功能特性

- ✅ 功能1
- ✅ 功能2

## 技术栈

- **前端**: React + TypeScript + Vite + MUI + Tailwind CSS
- **状态管理**: Zustand
- **测试**: Vitest + Testing Library

## 快速开始

### 安装依赖

\`\`\`bash
npm install
\`\`\`

### 配置环境变量

\`\`\`bash
cp .env.example .env.local
# 编辑 .env.local 填入实际配置
\`\`\`

### 启动开发服务器

\`\`\`bash
npm run dev
\`\`\`

访问 http://localhost:3000

### 运行测试

\`\`\`bash
npm test
\`\`\`

### 构建生产版本

\`\`\`bash
npm run build
\`\`\`

## 项目结构

\`\`\`
src/
├── components/    # 通用组件
├── pages/         # 页面
├── services/      # API 服务
├── stores/        # 全局状态
├── types/         # 类型定义
└── utils/         # 工具函数
\`\`\`
```

---

## 九、.gitignore 标准配置

```
# 依赖
node_modules/
.pnp
.pnp.js

# 构建输出
dist/
build/
.next/

# 环境变量（含敏感信息，绝不提交）
.env.local
.env.*.local

# 编辑器
.vscode/
.idea/
*.suo
*.ntvs*
*.njsproj
*.sln

# 操作系统
.DS_Store
Thumbs.db

# 测试覆盖率
coverage/

# 日志
*.log
npm-debug.log*
```
