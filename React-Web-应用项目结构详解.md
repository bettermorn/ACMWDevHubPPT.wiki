# 1 最小化的 Todo 应用

下面以一个用 **Vite + React** 搭建的「待办事项（Todo List）」应用为案例，讲解一个典型 React 项目中每个文件/文件夹的作用。这是2026年最主流的 React 项目脚手架方式（Create React App 已被官方弃用，Vite 成为事实标准）。

## 完整目录结构

```
todo-app/
├── node_modules/              # 依赖包安装目录
├── public/                    # 静态资源目录
│   ├── favicon.ico
│   └── robots.txt
├── src/                       # 源代码目录（核心开发区域）
│   ├── assets/                # 图片、字体等静态资源
│   │   └── logo.svg
│   ├── components/            # 可复用的UI组件
│   │   ├── TodoItem.jsx
│   │   ├── TodoList.jsx
│   │   └── TodoInput.jsx
│   ├── hooks/                 # 自定义Hook
│   │   └── useTodos.js
│   ├── context/                # 全局状态（Context API）
│   │   └── TodoContext.jsx
│   ├── pages/                  # 页面级组件（配合路由）
│   │   ├── Home.jsx
│   │   └── About.jsx
│   ├── services/               # 与后端/API交互的逻辑
│   │   └── todoApi.js
│   ├── styles/                 # 样式文件
│   │   ├── App.css
│   │   └── index.css
│   ├── utils/                  # 工具函数
│   │   └── formatDate.js
│   ├── App.jsx                 # 根组件
│   ├── main.jsx                # 应用入口文件
│   └── router.jsx              # 路由配置
├── .env                        # 环境变量
├── .eslintrc.cjs                # ESLint 代码规范配置
├── .gitignore                   # Git 忽略文件配置
├── index.html                   # HTML 模板（唯一的HTML文件，SPA入口）
├── package.json                 # 项目元数据与依赖声明
├── package-lock.json             # 依赖版本锁定文件
├── vite.config.js                # Vite 构建工具配置
└── README.md                      # 项目说明文档
```

# 中大型项目结构

实际工作中的中大型项目（比如一个电商网站）结构会复杂得多，下面以 **TypeScript + Vite + Redux Toolkit + React Router + Vitest + CI/CD** 搭建的"电商商城"项目为案例，展示更完整、更贴近真实生产环境的结构。

## 一、完整目录结构

```
ecommerce-app/
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions CI/CD 配置
├── .husky/
│   └── pre-commit                    # Git 提交前钩子（自动跑lint/test）
├── public/
│   ├── favicon.ico
│   └── manifest.json                 # PWA 应用清单
├── src/
│   ├── app/                          # 应用级配置
│   │   ├── store.ts                  # Redux store 配置
│   │   └── hooks.ts                  # 类型化的 useAppDispatch/useAppSelector
│   ├── features/                     # 按业务功能划分（feature-based）
│   │   ├── product/
│   │   │   ├── components/
│   │   │   │   ├── ProductCard.tsx
│   │   │   │   └── ProductList.tsx
│   │   │   ├── productSlice.ts       # Redux slice（该模块状态）
│   │   │   ├── productApi.ts         # RTK Query API定义
│   │   │   └── types.ts              # 该模块的TS类型
│   │   ├── cart/
│   │   │   ├── components/
│   │   │   │   ├── CartDrawer.tsx
│   │   │   │   └── CartItem.tsx
│   │   │   ├── cartSlice.ts
│   │   │   └── types.ts
│   │   └── auth/
│   │       ├── components/
│   │       │   └── LoginForm.tsx
│   │       ├── authSlice.ts
│   │       └── authApi.ts
│   ├── components/                   # 全局通用组件（与业务无关）
│   │   ├── layout/
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   └── Layout.tsx
│   │   ├── ui/                       # 基础UI组件（按钮、输入框等）
│   │   │   ├── Button.tsx
│   │   │   └── Spinner.tsx
│   │   └── ErrorBoundary.tsx
│   ├── pages/
│   │   ├── HomePage.tsx
│   │   ├── ProductDetailPage.tsx
│   │   ├── CheckoutPage.tsx
│   │   └── NotFoundPage.tsx
│   ├── routes/
│   │   └── AppRouter.tsx             # 路由配置（含懒加载）
│   ├── lib/                          # 第三方库的封装/初始化
│   │   └── axiosClient.ts
│   ├── hooks/                        # 跨功能复用的通用Hook
│   │   └── useDebounce.ts
│   ├── types/                        # 全局共享类型
│   │   └── index.d.ts
│   ├── constants/                    # 常量（枚举、配置项）
│   │   └── routes.ts
│   ├── styles/
│   │   └── globals.css
│   ├── App.tsx
│   ├── main.tsx
│   └── vite-env.d.ts                 # Vite 的TS环境类型声明
├── tests/                            # 集成测试（也可与组件同目录）
│   └── setup.ts
├── .env.development
├── .env.production
├── .eslintrc.cjs
├── .prettierrc
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── index.html
├── package.json
├── tsconfig.json
├── tsconfig.node.json
├── vite.config.ts
└── vitest.config.ts
```



## 二、与基础案例的核心差异说明

### 1. `features/` —— 按业务功能组织（而非按文件类型）

这是中大型项目最重要的架构转变。不再是把所有组件扔进一个 `components/` 文件夹，而是**每个业务模块自成一体**，把它的组件、状态、API、类型都放在一起。

**好处**：
- 修改"购物车"功能时，只需在 `features/cart/` 一个文件夹内工作，不用在 `components/`、`store/`、`api/` 之间来回跳转。
- 模块边界清晰，便于多人协作（不同开发者负责不同 feature，减少代码冲突）。
- 便于后期拆分为微前端或独立 npm 包。

示例 `features/product/productSlice.ts`：
```ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit'
import { Product } from './types'

interface ProductState {
  selectedProduct: Product | null
  filters: { category: string; priceRange: [number, number] }
}

const initialState: ProductState = {
  selectedProduct: null,
  filters: { category: 'all', priceRange: [0, 10000] },
}

const productSlice = createSlice({
  name: 'product',
  initialState,
  reducers: {
    selectProduct(state, action: PayloadAction) {
      state.selectedProduct = action.payload
    },
    setFilters(state, action: PayloadAction) {
      state.filters = action.payload
    },
  },
})

export const { selectProduct, setFilters } = productSlice.actions
export default productSlice.reducer
```

`features/product/productApi.ts`（RTK Query，自动处理请求缓存、loading、error状态）：
```ts
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react'
import { Product } from './types'

export const productApi = createApi({
  reducerPath: 'productApi',
  baseQuery: fetchBaseQuery({ baseUrl: import.meta.env.VITE_API_BASE_URL }),
  endpoints: (builder) => ({
    getProducts: builder.query({ query: () => '/products' }),
    getProductById: builder.query({ query: (id) => `/products/${id}` }),
  }),
})

export const { useGetProductsQuery, useGetProductByIdQuery } = productApi
```

### 2. `app/store.ts` —— Redux Store 统一装配

```ts
import { configureStore } from '@reduxjs/toolkit'
import cartReducer from '../features/cart/cartSlice'
import productReducer from '../features/product/productSlice'
import { productApi } from '../features/product/productApi'

export const store = configureStore({
  reducer: {
    cart: cartReducer,
    product: productReducer,
    [productApi.reducerPath]: productApi.reducer,
  },
  middleware: (getDefault) => getDefault().concat(productApi.middleware),
})

export type RootState = ReturnType
export type AppDispatch = typeof store.dispatch
```
**作用**：把分散在各 `features/*/xxxSlice.ts` 中的状态"注册"到一个统一的全局 store 中，这是整个应用状态管理的"中枢"。

`app/hooks.ts`（为了在 TypeScript 下获得完整类型提示）：
```ts
import { useDispatch, useSelector, TypedUseSelectorHook } from 'react-redux'
import type { RootState, AppDispatch } from './store'

export const useAppDispatch: () => AppDispatch = useDispatch
export const useAppSelector: TypedUseSelectorHook = useSelector
```

### 3. `routes/AppRouter.tsx` —— 路由与代码分割（懒加载）

```tsx
import { lazy, Suspense } from 'react'
import { createBrowserRouter, RouterProvider } from 'react-router-dom'
import Layout from '../components/layout/Layout'
import Spinner from '../components/ui/Spinner'

const HomePage = lazy(() => import('../pages/HomePage'))
const ProductDetailPage = lazy(() => import('../pages/ProductDetailPage'))
const CheckoutPage = lazy(() => import('../pages/CheckoutPage'))

const router = createBrowserRouter([
  {
    path: '/',
    element: ,
    children: [
      { index: true, element:  },
      { path: 'product/:id', element:  },
      { path: 'checkout', element:  },
    ],
  },
])

export default function AppRouter() {
  return (
    }>
      
    
  )
}
```
**作用**：`lazy()` 让每个页面组件被打包成**独立的 chunk 文件**，用户访问首页时不需要下载"结算页"的代码，减小首屏加载体积（这是性能优化的重要手段）。`Suspense` 在 chunk 加载过程中显示 loading 占位。

### 4. `components/ErrorBoundary.tsx` —— 错误边界

```tsx
import { Component, ErrorInfo, ReactNode } from 'react'

interface Props { children: ReactNode }
interface State { hasError: boolean }

export default class ErrorBoundary extends Component {
  state: State = { hasError: false }

  static getDerivedStateFromError() {
    return { hasError: true }
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    console.error('捕获到渲染错误:', error, info)
    // 可在此处上报到 Sentry 等监控平台
  }

  render() {
    if (this.state.hasError) return 
页面出错了，请刷新重试

    return this.props.children
  }
}
```
**作用**：捕获子组件树中的 JS 运行时错误，防止一个组件崩溃导致整个白屏，是生产级应用的必备防护层。React 目前仍要求用 class 组件实现（函数组件Hook暂不支持错误边界）。

### 5. `lib/axiosClient.ts` —— 网络请求统一封装

```ts
import axios from 'axios'

const axiosClient = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 10000,
})

// 请求拦截器：自动附加token
axiosClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('token')
  if (token) config.headers.Authorization = `Bearer ${token}`
  return config
})

// 响应拦截器：统一错误处理
axiosClient.interceptors.response.use(
  (res) => res.data,
  (error) => {
    if (error.response?.status === 401) {
      // 跳转登录页
    }
    return Promise.reject(error)
  }
)

export default axiosClient
```
**作用**：避免在每个 API 调用处重复写 token 处理、超时、错误拦截逻辑，统一管理请求行为。

### 6. 多环境变量文件

| 文件 | 生效时机 |
|---|---|
| `.env.development` | 运行 `npm run dev` 时加载 |
| `.env.production` | 运行 `npm run build` 时加载 |
| `.env.local`（通常被 `.gitignore`） | 本地个人覆盖配置，不提交到仓库 |

示例 `.env.production`：
```
VITE_API_BASE_URL=https://api.myshop.com
VITE_SENTRY_DSN=https://xxxx@sentry.io/xxxx
```

### 7. `tsconfig.json` —— TypeScript 配置

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "jsx": "react-jsx",
    "strict": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  },
  "include": ["src"]
}
```
**作用**：开启类型检查（`strict: true`），并配置路径别名 `@/`，使得代码中可以写 `import Button from '@/components/ui/Button'` 而不是冗长的相对路径 `../../../components/ui/Button`（需配合 `vite.config.ts` 中的 `resolve.alias` 同步设置）。

### 8. 测试相关文件

`features/cart/cartSlice.test.ts`（通常与被测文件同目录存放）：
```ts
import cartReducer, { addItem } from './cartSlice'

describe('cartSlice', () => {
  it('应能正确添加商品到购物车', () => {
    const initialState = { items: [] }
    const action = addItem({ id: '1', name: '商品A', price: 100, qty: 1 })
    const newState = cartReducer(initialState, action)
    expect(newState.items).toHaveLength(1)
  })
})
```
`tests/setup.ts`：配置测试环境全局项（如 `@testing-library/jest-dom` 的匹配器扩展）。
`vitest.config.ts`：Vitest 测试框架配置（测试环境用 jsdom 模拟浏览器 DOM）。

### 9. CI/CD 与容器化文件

`.github/workflows/ci.yml`：
```yaml
name: CI
on: [push, pull_request]
jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci
      - run: npm run lint
      - run: npm run test
      - run: npm run build
```
**作用**：每次推送代码或发起 PR 时，自动跑代码规范检查、单元测试、构建，确保代码质量，防止"坏代码"合并到主分支。

`Dockerfile`：
```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
```
**作用**：多阶段构建——第一阶段用 Node 环境编译出静态文件（`dist/`），第二阶段把编译产物扔进轻量的 Nginx 镜像里对外提供服务，最终镜像体积小且不含源码和 node_modules。

`.husky/pre-commit`：
```sh
npx lint-staged
```
**作用**：Git 提交前自动触发，运行 lint-staged（只对本次改动的文件做 lint + format），防止不规范代码进入版本库。



## 三、构建产物说明（`npm run build` 之后）

```
dist/
├── index.html
├── assets/
│   ├── index-a1b2c3.js       # 主JS bundle（文件名含哈希，便于缓存失效）
│   ├── vendor-d4e5f6.js      # 第三方库单独打包（react, react-dom等）
│   ├── ProductDetailPage-g7h8.js   # 路由懒加载产生的独立chunk
│   └── index-x9y8.css
```
**说明**：`dist/` 是最终部署到服务器/CDN 的文件夹，不会提交到 Git（已在 `.gitignore` 中排除）。文件名中的哈希值随内容变化而变化，配合浏览器长期缓存策略（`Cache-Control: max-age=31536000`），实现"内容不变就永久缓存，内容一变文件名就变"的最佳缓存实践。



# 基础案例和进阶案例结构对比总结

| 维度 | 基础案例（Todo） | 进阶案例（电商） |
|---|---|---|
| 组织方式 | 按文件类型（components/hooks/context） | 按业务功能（features/product, features/cart） |
| 状态管理 | Context API + useState | Redux Toolkit + RTK Query |
| 类型系统 | JavaScript | TypeScript |
| 路由 | 简单配置，无代码分割 | React Router + 懒加载分包 |
| 测试 | 无 | Vitest + Testing Library |
| 部署 | 无特殊配置 | Docker + Nginx + CI/CD 自动化 |
| 错误处理 | 无 | ErrorBoundary + 监控上报 |
| 适用规模 | 个人项目、学习、小工具 | 团队协作、生产级应用 |

**选择建议**：项目初期不必一开始就套用"进阶案例"的全部复杂度，应当随着项目增长逐步演进——例如先用 Context，发现状态管理逻辑变复杂、跨组件共享频繁、调试困难时再迁移到 Redux Toolkit；先用 `components/` 平铺结构，发现文件夹里组件数量失控（超过20-30个）时再重构为 `features/` 按功能划分。过度设计（premature architecture）反而会拖慢小项目的开发速度。


# React 前端 AI Agent 应用项目结构详解

AI Agent 应用（类似 ChatGPT / Claude / Cursor 这类对话式智能体产品）与普通电商 Web 应用相比，前端有几个**特有的工程难点**：

1. **流式响应渲染**（SSE / WebSocket，逐字/逐token显示，而非一次性拿到完整响应）
2. **Agent 执行过程可视化**（思考步骤、工具调用 Tool Call、调用结果、多轮推理轨迹）
3. **多会话管理**（历史对话列表、分支、重新生成）
4. **富文本渲染**（Markdown、代码高亮、图表、文件/图片附件）
5. **人机交互的中断控制**（停止生成、重新生成、编辑后重发）

下面以一个 **React + TypeScript + Vite + Zustand** 搭建的"AI Agent 对话助手"（类似 Claude/ChatGPT 风格，支持工具调用可视化）为案例，讲解项目结构。



## 一、完整目录结构

```
ai-agent-app/
├── public/
│   └── favicon.ico
├── src/
│   ├── app/
│   │   ├── store.ts                        # 全局状态入口（Zustand/Redux汇总）
│   │   └── providers.tsx                   # 全局Provider组合（主题/鉴权/状态等）
│   │
│   ├── features/                           # 按业务功能划分
│   │   ├── chat/                           # 【核心】对话功能
│   │   │   ├── components/
│   │   │   │   ├── ChatWindow.tsx          # 对话主窗口容器
│   │   │   │   ├── MessageList.tsx         # 消息列表（虚拟滚动）
│   │   │   │   ├── MessageBubble.tsx       # 单条消息气泡
│   │   │   │   ├── MessageInput.tsx        # 输入框（支持多行、快捷键、@/斜杠命令）
│   │   │   │   ├── StopGenerateButton.tsx  # 停止生成按钮
│   │   │   │   └── RegenerateButton.tsx    # 重新生成按钮
│   │   │   ├── hooks/
│   │   │   │   └── useChatStream.ts        # 【核心】流式对话Hook
│   │   │   ├── chatStore.ts                # 该模块状态（Zustand slice）
│   │   │   ├── chatApi.ts                  # 对话相关API（发送消息/历史记录）
│   │   │   └── types.ts
│   │   │
│   │   ├── agent-trace/                    # 【核心】Agent执行轨迹可视化
│   │   │   ├── components/
│   │   │   │   ├── AgentStepTimeline.tsx   # 推理步骤时间线
│   │   │   │   ├── ToolCallCard.tsx        # 工具调用卡片（展示入参/返回值/状态）
│   │   │   │   ├── ThoughtBlock.tsx        # "思考中"折叠面板（Chain-of-Thought）
│   │   │   │   └── TraceViewer.tsx         # 完整轨迹查看器（调试用）
│   │   │   └── types.ts
│   │   │
│   │   ├── conversation/                   # 会话（session）管理
│   │   │   ├── components/
│   │   │   │   ├── ConversationSidebar.tsx # 左侧历史会话列表
│   │   │   │   ├── ConversationItem.tsx
│   │   │   │   └── NewChatButton.tsx
│   │   │   ├── conversationStore.ts
│   │   │   └── conversationApi.ts
│   │   │
│   │   ├── tools/                          # 工具/插件（Function Calling / MCP）
│   │   │   ├── components/
│   │   │   │   ├── ToolListPanel.tsx       # 可用工具开关列表
│   │   │   │   └── McpServerConfig.tsx     # MCP Server 配置界面
│   │   │   ├── toolsStore.ts
│   │   │   └── types.ts
│   │   │
│   │   ├── agent-config/                   # Agent/模型配置
│   │   │   ├── components/
│   │   │   │   ├── ModelSelector.tsx       # 模型切换（GPT/Claude等）
│   │   │   │   ├── SystemPromptEditor.tsx  # System Prompt编辑
│   │   │   │   └── ParamsPanel.tsx         # temperature/max_tokens等参数
│   │   │   └── agentConfigStore.ts
│   │   │
│   │   ├── attachments/                    # 文件/图片上传
│   │   │   ├── components/
│   │   │   │   ├── FileUploader.tsx
│   │   │   │   └── AttachmentPreview.tsx
│   │   │   └── attachmentsStore.ts
│   │   │
│   │   └── auth/
│   │       ├── components/LoginForm.tsx
│   │       └── authStore.ts
│   │
│   ├── components/                         # 全局通用组件（与AI无关）
│   │   ├── layout/
│   │   │   ├── AppLayout.tsx
│   │   │   ├── Header.tsx
│   │   │   └── Sidebar.tsx
│   │   ├── markdown/
│   │   │   ├── MarkdownRenderer.tsx        # Markdown渲染（流式友好）
│   │   │   ├── CodeBlock.tsx               # 代码高亮+复制按钮
│   │   │   └── MermaidDiagram.tsx          # 图表渲染（可选）
│   │   ├── ui/
│   │   │   ├── Button.tsx
│   │   │   ├── Spinner.tsx
│   │   │   ├── Modal.tsx
│   │   │   └── Tooltip.tsx
│   │   └── ErrorBoundary.tsx
│   │
│   ├── lib/                                # 【核心】AI通信基础设施层
│   │   ├── sseClient.ts                    # SSE流式连接封装
│   │   ├── streamParser.ts                 # 流式chunk解析（拼token、解析事件）
│   │   ├── agentProtocol.ts                # 与后端Agent通信的消息协议定义
│   │   ├── wsClient.ts                     # WebSocket封装（若用双向通信）
│   │   └── axiosClient.ts                  # 普通REST请求封装
│   │
│   ├── hooks/                              # 跨功能通用Hook
│   │   ├── useAutoScroll.ts                # 消息列表自动滚底
│   │   ├── useCopyToClipboard.ts
│   │   └── useLocalStorage.ts
│   │
│   ├── types/
│   │   ├── message.ts                      # Message/Role/Content类型定义
│   │   ├── agent.ts                        # AgentEvent/Step类型定义
│   │   └── tool.ts                         # ToolCall/ToolResult类型定义
│   │
│   ├── utils/
│   │   ├── tokenCounter.ts                 # 预估token数（控制上下文长度）
│   │   └── formatTimestamp.ts
│   │
│   ├── constants/
│   │   └── agentEvents.ts                  # SSE事件类型常量
│   │
│   ├── styles/
│   │   └── globals.css
│   ├── App.tsx
│   ├── main.tsx
│   └── vite-env.d.ts
│
├── .env
├── package.json
├── tsconfig.json
└── vite.config.ts
```

-

## 二、核心难点一：流式响应（Streaming）

这是 AI Agent 应用与普通 CRUD 应用**最本质的区别**。后端通常以 SSE（Server-Sent Events）或 WebSocket 方式，把回答逐 token 推送给前端。

### `src/types/agent.ts` —— 定义事件协议

```ts
// Agent 推送给前端的事件类型（与后端协议对齐）
export type AgentEvent =
  | { type: 'token'; content: string }                         // 逐字输出
  | { type: 'thought'; content: string }                        // 思考过程（CoT）
  | { type: 'tool_call'; id: string; name: string; args: object }   // 发起工具调用
  | { type: 'tool_result'; id: string; result: unknown; status: 'success' | 'error' }
  | { type: 'message_done'; messageId: string }                 // 本轮回复结束
  | { type: 'error'; message: string }

export interface Message {
  id: string
  role: 'user' | 'assistant' | 'system' | 'tool'
  content: string
  steps?: AgentStep[]           // 本条消息关联的Agent执行步骤（思考+工具调用）
  status: 'pending' | 'streaming' | 'done' | 'error'
  createdAt: number
}

export interface AgentStep {
  type: 'thought' | 'tool_call'
  toolName?: string
  toolArgs?: object
  toolResult?: unknown
  status: 'running' | 'success' | 'error'
}
```

### `src/lib/sseClient.ts` —— 流式连接封装

```ts
// 基于 fetch + ReadableStream 实现（比原生EventSource更灵活，可自定义headers/body）
export async function connectSSE(
  url: string,
  body: object,
  onEvent: (raw: string) => void,
  signal: AbortSignal
) {
  const response = await fetch(url, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(body),
    signal, // 支持用户点击"停止生成"时中断请求
  })

  if (!response.body) throw new Error('无响应流')

  const reader = response.body.getReader()
  const decoder = new TextDecoder()
  let buffer = ''

  while (true) {
    const { done, value } = await reader.read()
    if (done) break
    buffer += decoder.decode(value, { stream: true })

    // SSE协议以 "\n\n" 分隔每个事件
    const parts = buffer.split('\n\n')
    buffer = parts.pop() ?? ''
    for (const part of parts) {
      const line = part.replace(/^data: /, '').trim()
      if (line) onEvent(line)
    }
  }
}
```
**作用**：这是整个 Agent 应用的"血管"——负责和后端建立长连接、不断读取数据块（chunk）、按 SSE 协议切分出一条条独立事件，交给上层解析。

### `src/lib/streamParser.ts` —— 事件解析与分发

```ts
import { AgentEvent } from '../types/agent'

export function parseAgentEvent(raw: string): AgentEvent | null {
  try {
    return JSON.parse(raw) as AgentEvent
  } catch {
    return null // 忽略无法解析的心跳包等
  }
}
```

### `src/features/chat/hooks/useChatStream.ts` —— 【核心】流式对话Hook

```ts
import { useRef, useState, useCallback } from 'react'
import { connectSSE } from '../../../lib/sseClient'
import { parseAgentEvent } from '../../../lib/streamParser'
import { useChatStore } from '../chatStore'

export function useChatStream() {
  const [isGenerating, setIsGenerating] = useState(false)
  const abortRef = useRef(null)
  const { appendToken, addStep, updateStepResult, finishMessage, addMessage } = useChatStore()

  const sendMessage = useCallback(async (content: string, conversationId: string) => {
    const userMsgId = addMessage({ role: 'user', content })
    const assistantMsgId = addMessage({ role: 'assistant', content: '', status: 'streaming' })

    setIsGenerating(true)
    abortRef.current = new AbortController()

    await connectSSE(
      '/api/agent/chat',
      { conversationId, message: content },
      (raw) => {
        const event = parseAgentEvent(raw)
        if (!event) return

        switch (event.type) {
          case 'token':
            appendToken(assistantMsgId, event.content)       // 逐字追加，触发UI增量渲染
            break
          case 'thought':
            addStep(assistantMsgId, { type: 'thought', content: event.content })
            break
          case 'tool_call':
            addStep(assistantMsgId, {
              type: 'tool_call', toolName: event.name, toolArgs: event.args, status: 'running',
            })
            break
          case 'tool_result':
            updateStepResult(assistantMsgId, event.id, event.result, event.status)
            break
          case 'message_done':
            finishMessage(assistantMsgId)
            setIsGenerating(false)
            break
          case 'error':
            finishMessage(assistantMsgId, 'error')
            setIsGenerating(false)
            break
        }
      },
      abortRef.current.signal
    )
  }, [])

  const stopGenerating = useCallback(() => {
    abortRef.current?.abort()   // 中断fetch请求，对应"停止生成"按钮
    setIsGenerating(false)
  }, [])

  return { sendMessage, stopGenerating, isGenerating }
}
```
**作用**：把"发消息→建立流→逐事件更新状态→结束/中断"这一整套复杂逻辑封装成一个 Hook，组件只需调用 `sendMessage()` 和 `stopGenerating()`，无需关心底层协议细节。这是整个应用中最核心、最需要仔细设计的一段代码。

---

## 三、核心难点二：Agent 执行轨迹可视化

与普通聊天机器人不同，**Agent** 的特点是会"思考→调用工具→观察结果→再思考"循环多轮（ReAct模式），前端需要把这个过程可视化展示给用户（类似 Cursor/Claude Code 展示"正在读取文件""正在执行命令"）。

### `src/features/agent-trace/components/ToolCallCard.tsx`

```tsx
import { AgentStep } from '../../../types/agent'
import { useState } from 'react'

export default function ToolCallCard({ step }: { step: AgentStep }) {
  const [expanded, setExpanded] = useState(false)

  const statusIcon = {
    running: '⏳',
    success: '✅',
    error: '❌',
  }[step.status]

  return (
    
 setExpanded(!expanded)}>
      

        {statusIcon}
        调用工具：{step.toolName}
      

      {expanded && (
        

          
入参: {JSON.stringify(step.toolArgs, null, 2)}

          {step.toolResult !== undefined && (
            
返回: {JSON.stringify(step.toolResult, null, 2)}

          )}
        

      )}
    

  )
}
```

### `src/features/agent-trace/components/AgentStepTimeline.tsx`

```tsx
import { AgentStep } from '../../../types/agent'
import ToolCallCard from './ToolCallCard'
import ThoughtBlock from './ThoughtBlock'

export default function AgentStepTimeline({ steps }: { steps: AgentStep[] }) {
  return (
    

      {steps.map((step, i) =>
        step.type === 'thought'
          ? 
          : 
      )}
    

  )
}
```

### `MessageBubble.tsx` 整合展示

```tsx
export default function MessageBubble({ message }: { message: Message }) {
  return (
    

      {message.steps && message.steps.length > 0 && (
           {/* 先展示思考/工具调用过程 */}
      )}
        {/* 再展示最终文字回复 */}
      {message.status === 'streaming' && }
    

  )
}
```

**效果**：用户看到的界面类似——
```
🤔 正在思考：用户想查询今天的天气...
⏳ 调用工具：get_weather({"city": "北京"})
✅ 调用工具：get_weather → {"temp": 22, "condition": "晴"}
今天北京天气晴朗，气温22°C。
```

---

## 四、核心难点三：Markdown + 代码高亮渲染

Agent 回复中经常包含代码块、表格、公式，且是**边流式输出边渲染**（内容不完整时也要尽量正确解析，不能出现渲染崩溃）。

### `src/components/markdown/MarkdownRenderer.tsx`

```tsx
import ReactMarkdown from 'react-markdown'
import remarkGfm from 'remark-gfm'
import CodeBlock from './CodeBlock'

export default function MarkdownRenderer({ content }: { content: string }) {
  return (
          remarkPlugins={[remarkGfm]}
      components={{
        code({ className, children, ...props }) {
          const match = /language-(\w+)/.exec(className || '')
          return match
            ? 
            : {children}
        },
      }}
    >
      {content}
    
  )
}
```

### `src/components/markdown/CodeBlock.tsx`

```tsx
import { Prism as SyntaxHighlighter } from 'react-syntax-highlighter'
import { useState } from 'react'

export default function CodeBlock({ language, code }: { language: string; code: string }) {
  const [copied, setCopied] = useState(false)

  const handleCopy = () => {
    navigator.clipboard.writeText(code)
    setCopied(true)
    setTimeout(() => setCopied(false), 1500)
  }

  return (
    

      

        {language}
        {copied ? '已复制' : '复制'}

      

      {code}
    

  )
}
```

**常用库**：`react-markdown`（渲染）+ `remark-gfm`（支持表格/删除线）+ `react-syntax-highlighter`（代码高亮）+ `rehype-katex`（数学公式，可选）。



## 五、核心难点四：会话状态管理（Zustand 示例）

对话类应用的状态比普通应用复杂：既要管理"当前流式生成中的那条消息"（高频更新），又要管理"历史会话列表"（低频更新），用 Zustand 比 Redux 更轻量、更适合这种细粒度高频更新场景。

### `src/features/chat/chatStore.ts`

```ts
import { create } from 'zustand'
import { Message, AgentStep } from '../../types/agent'
import { nanoid } from 'nanoid'

interface ChatState {
  messages: Message[]
  addMessage: (msg: Partial) => string
  appendToken: (id: string, token: string) => void
  addStep: (msgId: string, step: AgentStep) => void
  updateStepResult: (msgId: string, stepId: string, result: unknown, status: 'success'|'error') => void
  finishMessage: (id: string, status?: 'done' | 'error') => void
}

export const useChatStore = create((set) => ({
  messages: [],

  addMessage: (msg) => {
    const id = nanoid()
    set((state) => ({
      messages: [...state.messages, { id, role: 'user', content: '', status: 'pending', createdAt: Date.now(), ...msg }],
    }))
    return id
  },

  // 关键性能点：只更新对应消息，避免整个列表重渲染
  appendToken: (id, token) => set((state) => ({
    messages: state.messages.map((m) =>
      m.id === id ? { ...m, content: m.content + token } : m
    ),
  })),

  addStep: (msgId, step) => set((state) => ({
    messages: state.messages.map((m) =>
      m.id === msgId ? { ...m, steps: [...(m.steps ?? []), step] } : m
    ),
  })),

  updateStepResult: (msgId, stepId, result, status) => set((state) => ({
    messages: state.messages.map((m) =>
      m.id === msgId
        ? { ...m, steps: m.steps?.map((s) => s.toolName === stepId ? { ...s, toolResult: result, status } : s) }
        : m
    ),
  })),

  finishMessage: (id, status = 'done') => set((state) => ({
    messages: state.messages.map((m) => m.id === id ? { ...m, status } : m),
  })),
}))
```

**为什么用 Zustand 而非 Redux**：流式更新时 `appendToken` 可能每秒触发几十次 `setState`，Zustand 的轻量订阅机制（组件可以只订阅自己关心的那条 message）比 Redux 的全局 `useSelector` 重新比较开销更小，是 AI 对话类应用的主流选择（ChatGPT网页版、很多开源Agent UI都用类似的轻量store）。



## 六、核心难点五：长列表性能（虚拟滚动）

长对话历史（上百条消息）如果全部渲染到 DOM 会很卡，通常用虚拟滚动库。

### `src/features/chat/components/MessageList.tsx`

```tsx
import { Virtuoso } from 'react-virtuoso'
import { useChatStore } from '../chatStore'
import MessageBubble from './MessageBubble'
import { useAutoScroll } from '../../../hooks/useAutoScroll'

export default function MessageList() {
  const messages = useChatStore((s) => s.messages)
  const virtuosoRef = useAutoScroll(messages) // 新消息/流式更新时自动滚到底部

  return (
          ref={virtuosoRef}
      data={messages}
      itemContent={(_, message) => }
      followOutput="smooth"   // 流式输出时跟随滚动
    />
  )
}
```



## 七、目录结构对比表（与普通电商应用的差异）

| 模块 | 普通Web应用 | AI Agent应用 |
|---|---|---|
| 数据获取方式 | 一次性 REST 请求 | SSE/WebSocket **流式**推送，需要 `sseClient` + `streamParser` |
| 状态更新频率 | 低频（用户操作触发） | 高频（每个token都可能触发UI更新），对渲染性能要求更高 |
| 核心业务模块 | `product/`、`cart/`、`order/` | `chat/`、`agent-trace/`、`tools/`、`agent-config/` |
| 特有组件 | 商品卡片、购物车 | `ToolCallCard`、`ThoughtBlock`、`TypingCursor`、`MarkdownRenderer` |
| 中断/取消机制 | 一般不需要 | **必需**（AbortController 实现"停止生成"） |
| 长列表优化 | 分页 | 虚拟滚动 + 流式自动滚底 |
| 特有基础设施层 | `axiosClient` | `sseClient`、`wsClient`、`agentProtocol`、`tokenCounter` |



## 八、数据流全景图

```
用户在 MessageInput 输入并发送
        │
        ▼
useChatStream.sendMessage()
        │
        ├─ chatStore.addMessage()  → 立即显示"用户消息" + "助手消息(占位,streaming中)"
        │
        ▼
sseClient.connectSSE()  ── POST /api/agent/chat，建立流式连接
        │
        ▼
   后端Agent开始执行(可能经过多轮 ReAct 循环)：
        │
        ├─ event: thought       → streamParser解析 → chatStore.addStep('thought')      → ThoughtBlock渲染
        ├─ event: tool_call     → streamParser解析 → chatStore.addStep('tool_call')     → ToolCallCard显示"⏳调用中"
        ├─ event: tool_result   → streamParser解析 → chatStore.updateStepResult()        → ToolCallCard更新为"✅完成"
        ├─ event: token (×N)    → streamParser解析 → chatStore.appendToken()             → MessageBubble逐字刷新
        └─ event: message_done  → chatStore.finishMessage()  → 停止loading状态，光标消失
        │
        ▼
MarkdownRenderer 实时渲染累积的 content（含代码高亮）
        │
        ▼
用户可点击"停止生成"(abortRef.abort()) 或 "重新生成"(重新调用sendMessage)
```



## 九、依赖包清单（典型 `package.json`）

```json
{
  "dependencies": {
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "zustand": "^5.0.0",
    "react-router-dom": "^7.0.0",
    "react-markdown": "^9.0.0",
    "remark-gfm": "^4.0.0",
    "react-syntax-highlighter": "^15.6.0",
    "react-virtuoso": "^4.10.0",
    "nanoid": "^5.0.0",
    "axios": "^1.7.0"
  },
  "devDependencies": {
    "vite": "^6.0.0",
    "typescript": "^5.6.0",
    "@vitejs/plugin-react": "^4.3.0",
    "vitest": "^2.1.0"
  }
}
```



## 十、进阶扩展方向

| 需求 | 扩展方案 |
|---|---|
| **多Agent协作/子Agent** | `agent-trace/` 下增加树形结构（`TraceTree.tsx`），展示主Agent派生子Agent的嵌套调用链（类似本对话中的 Agent/Workflow 工具） |
| **本地工具执行结果较大（文件/图片）** | `attachments/` 增加预览组件，`ToolCallCard` 支持渲染非文本返回值（表格/图表） |
| **多模型/多Provider切换** | `agent-config/` 中抽象 `ProviderAdapter` 接口，统一不同厂商（OpenAI/Anthropic/本地模型）的流式协议差异 |
| **离线/断线重连** | `sseClient` 增加重连与"从断点续传"逻辑（记录已接收的offset） |
| **语音输入/输出** | 新增 `features/voice/`，封装 Web Speech API 或流式TTS |
| **权限确认（如执行危险工具前需用户确认）** | `tool_call` 事件增加 `requireConfirmation` 字段，`ToolCallCard` 弹出确认按钮，确认后再POST继续执行 |



## 总结

React 做 AI Agent 应用的项目结构，相比传统 Web 应用，核心差异集中在**三层新增的基础设施**：

1. **`lib/sseClient.ts` + `streamParser.ts`** —— 处理流式通信，这是最容易踩坑也最核心的一层；
2. **`features/agent-trace/`** —— Agent 思考与工具调用过程的可视化，是"Agent应用"区别于普通"聊天机器人"的标志性模块；
3. **`chatStore` 的高频局部更新设计** —— 流式场景下的性能优化思路（逐 token 更新单条消息，而非整个消息列表）。

# React + LangGraph/AutoGen AI Agent 项目结构详解（案例说明）

下面以一个具体案例——**"智能研究助手"（AI Research Copilot）**——来说明如何组织 React 前端 + LangGraph（或 AutoGen）后端的 AI Agent 项目。这个案例具备代表性：支持多轮对话、工具调用（联网搜索、代码执行、文档检索）、流式输出、人工审核（Human-in-the-Loop）、多智能体协作（规划者/执行者/审核者），能覆盖大多数真实项目会遇到的结构性问题。



## 一、整体架构概览

```
┌─────────────────────────────┐        HTTP/SSE/WebSocket        ┌──────────────────────────────┐
│          前端 (React)         │ ───────────────────────────────▶ │        后端 (FastAPI)          │
│  - 对话界面 / 流式渲染         │ ◀─────────────────────────────── │  - Agent 编排 (LangGraph/AutoGen)│
│  - 工具调用可视化             │                                   │  - 工具层 (Tools)               │
│  - 人工审核/中断交互           │                                   │  - 记忆/状态存储 (Checkpoint)   │
│  - 状态管理 (Zustand/Redux)   │                                   │  - LLM 调用层 (OpenAI/Claude等) │
└─────────────────────────────┘                                   └──────────────────────────────┘
                                                                                │
                                                                                ▼
                                                                  ┌──────────────────────────┐
                                                                  │  向量库 / 数据库 / 外部API  │
                                                                  │ (Pinecone/PGVector/搜索引擎)│
                                                                  └──────────────────────────┘
```

**核心设计原则：**
- 前后端彻底解耦，前端只负责"渲染状态流"，不包含任何 Agent 逻辑。
- 后端用 LangGraph（图状态机）或 AutoGen（多智能体对话）来编排 Agent，并通过流式协议（SSE 或 WebSocket）把中间步骤（思考、工具调用、工具结果）实时推给前端。
- Agent 的"状态"（state/checkpoint）独立于请求生命周期持久化，支持多轮对话、中断恢复、人工审核。



## 二、后端结构（LangGraph 版本）

LangGraph 的核心是"状态图"：节点（Node）代表一次 LLM 调用或工具调用，边（Edge）决定流转逻辑，State 是在节点间传递的共享数据结构。

```
backend/
├── app/
│   ├── main.py                     # FastAPI 入口，挂载路由、CORS、生命周期事件
│   ├── api/
│   │   ├── routes_chat.py          # /chat/stream  接收用户消息，触发 Agent 执行并以 SSE 方式返回
│   │   ├── routes_session.py       # 会话管理：创建/查询/删除会话
│   │   └── routes_hitl.py          # Human-in-the-Loop：接收人工审核/修改的恢复请求
│   │
│   ├── agent/
│   │   ├── graph.py                # 核心：StateGraph 定义，节点与边的编排
│   │   ├── state.py                # TypedDict/Pydantic 定义的 AgentState（messages, plan, tool_results...）
│   │   ├── nodes/
│   │   │   ├── planner_node.py     # 规划节点：拆解用户任务为子任务
│   │   │   ├── researcher_node.py  # 执行节点：调用搜索/检索工具
│   │   │   ├── coder_node.py       # 执行节点：生成并运行代码
│   │   │   ├── reviewer_node.py    # 审核节点：校验结果是否满足要求
│   │   │   └── responder_node.py   # 汇总节点：生成最终回答
│   │   ├── edges/
│   │   │   └── routing.py          # 条件边逻辑：根据 state 决定下一步走向哪个节点
│   │   └── checkpoint.py           # 持久化：使用 SqliteSaver/PostgresSaver 保存 state，支持断点续跑
│   │
│   ├── tools/
│   │   ├── web_search.py           # 封装 Tavily/Serper 等搜索 API
│   │   ├── code_executor.py        # 沙箱代码执行工具
│   │   ├── vector_retriever.py     # RAG 检索工具（连接向量库）
│   │   └── tool_registry.py        # 工具注册表，供 LLM function-calling 使用
│   │
│   ├── llm/
│   │   ├── providers.py            # 封装 OpenAI/Anthropic/本地模型的统一调用接口
│   │   └── prompts/
│   │       ├── planner_prompt.py
│   │       ├── researcher_prompt.py
│   │       └── reviewer_prompt.py
│   │
│   ├── memory/
│   │   ├── short_term.py           # 会话内记忆（对话历史裁剪、压缩）
│   │   └── long_term.py            # 跨会话记忆（用户画像、历史摘要，存入向量库）
│   │
│   ├── streaming/
│   │   └── sse_emitter.py          # 把 LangGraph 的 stream_events 转换成前端可读的 SSE 事件格式
│   │
│   └── config.py                   # 环境变量、模型参数配置
│
├── tests/
│   ├── test_graph.py
│   └── test_tools.py
│
├── requirements.txt
└── Dockerfile
```

### 关键代码片段（graph.py）

```python
from langgraph.graph import StateGraph, END
from app.agent.state import AgentState
from app.agent.nodes import planner_node, researcher_node, coder_node, reviewer_node, responder_node

workflow = StateGraph(AgentState)

workflow.add_node("planner", planner_node)
workflow.add_node("researcher", researcher_node)
workflow.add_node("coder", coder_node)
workflow.add_node("reviewer", reviewer_node)
workflow.add_node("responder", responder_node)

workflow.set_entry_point("planner")

workflow.add_conditional_edges(
    "planner",
    lambda state: state["next_step"],   # 根据规划结果决定走向
    {"research": "researcher", "code": "coder"}
)

workflow.add_edge("researcher", "reviewer")
workflow.add_edge("coder", "reviewer")

workflow.add_conditional_edges(
    "reviewer",
    lambda state: "pass" if state["approved"] else "retry",
    {"pass": "responder", "retry": "planner"}
)

workflow.add_edge("responder", END)

graph = workflow.compile(checkpointer=checkpoint.get_saver(), interrupt_before=["responder"])
```

`interrupt_before=["responder"]` 就是实现**人工审核**的关键——图会在 responder 节点前暂停，等待 `/hitl` 接口传入人工决定后再 `graph.update_state()` 恢复执行。



## 三、后端结构（AutoGen 版本）

AutoGen 的核心不是"图"，而是"多个 Agent 之间的对话"（GroupChat / Conversable Agent），适合强调"角色扮演式协作"的场景。

```
backend/
├── app/
│   ├── main.py
│   ├── api/
│   │   └── routes_chat.py          # 触发 GroupChatManager，流式返回每个 Agent 的发言
│   │
│   ├── agents/
│   │   ├── agent_factory.py        # 统一创建各类 ConversableAgent 的工厂
│   │   ├── user_proxy.py           # UserProxyAgent：代表用户，可执行代码/工具（human_input_mode 控制是否需要人工确认）
│   │   ├── planner_agent.py        # 规划者 Agent
│   │   ├── researcher_agent.py     # 研究者 Agent（挂载搜索工具）
│   │   ├── coder_agent.py          # 程序员 Agent（挂载代码执行工具）
│   │   ├── critic_agent.py         # 评审 Agent，负责挑错、打回
│   │   └── group_chat.py           # GroupChat + GroupChatManager 编排多 Agent 对话顺序
│   │
│   ├── tools/                      # 与 LangGraph 版本类似，供 Agent 注册为 function/tool
│   │   ├── web_search.py
│   │   └── code_executor.py
│   │
│   ├── streaming/
│   │   └── autogen_stream_adapter.py  # 监听 AutoGen 的消息回调，转换为 SSE 事件
│   │
│   ├── memory/
│   │   └── conversation_store.py    # 保存群聊历史，支持会话恢复
│   │
│   └── config.py
│
├── requirements.txt
└── Dockerfile
```

### 关键代码片段（group_chat.py）

```python
from autogen import GroupChat, GroupChatManager
from app.agents import planner_agent, researcher_agent, coder_agent, critic_agent, user_proxy

agents = [user_proxy, planner_agent, researcher_agent, coder_agent, critic_agent]

groupchat = GroupChat(
    agents=agents,
    messages=[],
    max_round=12,
    speaker_selection_method="auto",   # 由 LLM 动态决定下一个发言的 Agent
)

manager = GroupChatManager(groupchat=groupchat, llm_config=llm_config)

def run_task(user_input: str, session_id: str):
    user_proxy.initiate_chat(manager, message=user_input)
    # 每条消息通过注册的 hook 实时推送给 SSE adapter
```

**LangGraph vs AutoGen 的结构性差异：**

| 维度 | LangGraph | AutoGen |
|---|---|---|
| 编排模型 | 显式状态图（节点+边），流程可控、可视化 | 多智能体对话（群聊），流程相对"涌现式" |
| 适合场景 | 流程确定、需要精确控制/回溯/中断的任务 | 角色协作、头脑风暴式、不强求固定流程的任务 |
| 状态管理 | 内置 Checkpointer，天然支持持久化与断点续跑 | 需要额外封装 conversation_store 来做持久化 |
| 人工介入 | `interrupt_before/after` 原生支持 | 通过 `UserProxyAgent(human_input_mode=...)` 实现 |
| 前端对接难度 | 中等（需要把 state diff 转成事件流） | 略高（需要监听消息回调并归类角色） |



## 四、前端结构（React）

无论后端用 LangGraph 还是 AutoGen，前端结构基本一致，因为前端只消费"事件流"，不关心后端具体用什么编排框架。

```
frontend/
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   │
│   ├── api/
│   │   ├── client.ts                # Axios/fetch 封装，统一加 Header、错误处理
│   │   ├── chatStream.ts            # 封装 SSE/WebSocket 连接，解析事件（token/tool_call/tool_result/interrupt）
│   │   └── types.ts                 # 与后端约定的事件/消息类型（强烈建议用 OpenAPI 或 zod 做契约校验）
│   │
│   ├── store/                       # 全局状态（Zustand 或 Redux Toolkit）
│   │   ├── chatStore.ts             # 对话消息列表、流式增量更新逻辑
│   │   ├── agentStore.ts            # Agent 执行状态（当前节点/当前发言 Agent、是否在等待人工审核）
│   │   └── sessionStore.ts          # 会话列表、当前会话 id
│   │
│   ├── components/
│   │   ├── chat/
│   │   │   ├── ChatWindow.tsx
│   │   │   ├── MessageBubble.tsx    # 区分：用户消息 / AI 回答 / Agent 思考过程（可折叠）
│   │   │   └── StreamingCursor.tsx  # 打字机效果光标
│   │   │
│   │   ├── agent-trace/
│   │   │   ├── AgentTimeline.tsx    # 可视化展示 LangGraph 节点流转 or AutoGen 多角色对话时间线
│   │   │   ├── ToolCallCard.tsx     # 展示某次工具调用的输入/输出（可展开 JSON）
│   │   │   └── PlanView.tsx         # 展示 Planner 拆出的子任务清单及完成状态
│   │   │
│   │   ├── hitl/
│   │   │   └── ApprovalPanel.tsx    # 人工审核面板：批准/拒绝/修改后继续
│   │   │
│   │   └── common/
│   │       ├── Sidebar.tsx          # 会话列表
│   │       └── Markdown.tsx         # 渲染 LLM 返回的 Markdown/代码块
│   │
│   ├── hooks/
│   │   ├── useChatStream.ts         # 封装建立连接、累积 token、处理中断事件的逻辑
│   │   └── useAgentEvents.ts        # 解析不同事件类型并分发给对应 store
│   │
│   └── pages/
│       ├── ChatPage.tsx
│       └── SessionHistoryPage.tsx
│
├── package.json
└── vite.config.ts
```

### 关键代码片段（前端消费 SSE 流）

```typescript
// hooks/useChatStream.ts
export function useChatStream(sessionId: string) {
  const appendToken = useChatStore(s => s.appendToken);
  const setAgentState = useAgentStore(s => s.setState);
  const setPendingApproval = useAgentStore(s => s.setPendingApproval);

  const send = async (userMessage: string) => {
    const response = await fetch(`/api/chat/stream?session_id=${sessionId}`, {
      method: "POST",
      body: JSON.stringify({ message: userMessage }),
    });
    const reader = response.body!.getReader();
    const decoder = new TextDecoder();

    while (true) {
      const { value, done } = await reader.read();
      if (done) break;
      const chunk = decoder.decode(value);

      for (const line of chunk.split("\n\n")) {
        if (!line.startsWith("data:")) continue;
        const event = JSON.parse(line.replace("data:", ""));

        switch (event.type) {
          case "token":
            appendToken(event.content);           // 流式文字增量
            break;
          case "node_start":                       // LangGraph: 节点开始 / AutoGen: 某 Agent 开始发言
            setAgentState({ activeNode: event.node });
            break;
          case "tool_call":
            useAgentStore.getState().addToolCall(event.tool, event.args);
            break;
          case "interrupt":                         // 需要人工审核
            setPendingApproval(event.payload);
            break;
          case "end":
            useChatStore.getState().finalizeMessage();
            break;
        }
      }
    }
  };

  return { send };
}
```

### 关键代码片段（人工审核恢复执行）

```typescript
// components/hitl/ApprovalPanel.tsx
async function approve(sessionId: string, decision: "approve" | "reject", edits?: string) {
  await fetch(`/api/hitl/resume`, {
    method: "POST",
    body: JSON.stringify({ session_id: sessionId, decision, edits }),
  });
  // 后端收到后调用 graph.update_state(...) 并 graph.stream(None, ...) 从中断点继续执行
}
```


## 五、前后端事件协议约定（关键粘合层）

这是整个项目能否跑通的关键，建议显式定义一套事件 Schema（无论 LangGraph 还是 AutoGen 都统一转换成这套协议）：

```json
{ "type": "node_start", "node": "researcher" }
{ "type": "token", "content": "根据最新资料显示..." }
{ "type": "tool_call", "tool": "web_search", "args": {"query": "2026年AI Agent发展趋势"} }
{ "type": "tool_result", "tool": "web_search", "result": [...] }
{ "type": "interrupt", "payload": {"reason": "需要确认执行代码", "pending_action": {...}} }
{ "type": "error", "message": "..." }
{ "type": "end" }
```

LangGraph 版本的实现方式：在 `sse_emitter.py` 里用 `graph.astream_events(...)` 监听 `on_chain_start`、`on_tool_start`、`on_chat_model_stream` 等事件，映射成上述协议。

AutoGen 版本的实现方式：给每个 Agent 注册 `register_reply` 回调或使用 `on_message` hook，在每次消息产生时映射成上述协议。



## 六、部署架构简图

```
┌────────────┐   Nginx/CDN   ┌────────────┐
│  React SPA │ ─────────────▶│  静态资源   │
└────────────┘                └────────────┘
       │ API 请求（/api/*）
       ▼
┌─────────────────────┐
│ FastAPI (Uvicorn/    │──▶ Redis（会话态/限流）
│ Gunicorn, 多worker）  │──▶ Postgres（LangGraph Checkpoint / 会话历史）
└─────────────────────┘──▶ 向量数据库（RAG）
       │
       ▼
  LLM Provider (OpenAI/Anthropic/本地vLLM)
```

容器化时通常用 `docker-compose` 把 `frontend`、`backend`、`postgres`、`redis`、`vector-db` 编排在一起，生产环境再拆到 Kubernetes。



## 七、小结：选型建议

- **任务流程相对固定、需要严谨的状态控制、断点恢复、审核节点** → 优先选 **LangGraph**，项目结构围绕"节点/边/状态"组织。
- **任务更偏向多角色协作、头脑风暴、不要求严格流程、希望利用 Agent 间自由对话涌现出更优方案** → 优先选 **AutoGen**，项目结构围绕"Agent 角色定义 + GroupChat 编排"组织。
- 两者的**前端结构几乎可以复用**，核心是前端与后端之间约定好统一的流式事件协议，这样切换/混用编排框架时前端代码改动极小。
