---
name: frontend-standards
description: >
  前端开发规范技能。当编写前端代码、创建组件、开发页面、代码审查、重构时自动应用此规范。
  覆盖组件设计、状态管理、API 交互、样式规范、性能优化、可访问性、安全、测试。
  适用于 Vue3（Composition API）/ React（Hooks）项目。
---

# 前端开发规范

## 概述

本技能定义了前端项目的开发规范，确保 UI 代码质量、一致性和可维护性。
当执行前端编码任务时，遵循以下规范。遇到规范冲突时，以项目已有约定优先。

---

## 1. 编码风格

### 1.1 命名规范

| 类型 | 风格 | 示例 |
|------|------|------|
| 文件名 | kebab-case | `user-profile.vue`、`use-auth.ts`、`hero-card.jsx` |
| 组件名 | PascalCase | `UserProfile`、`HeroCard`、`BattleSim` |
| 变量/函数 | camelCase | `getUserInfo()`、`handleSubmit`、`isLoading` |
| 常量 | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`、`API_BASE_URL` |
| Props | camelCase | `userName`、`isVisible` |
| Events (Vue) | kebab-case | `@update:model-value`、`@item-click` |
| 路由路径 | kebab-case | `/user-profile`、`/battle-sim` |
| CSS 类名 | BEM 或 kebab-case | `.hero-card__title`、`.battle-result--win` |
| Store 文件 | camelCase | `useUserStore.ts`、`useGameStore.ts` |

### 1.2 注释规范

```typescript
/**
 * 根据英雄 ID 获取战斗数据
 *
 * @param heroId - 英雄唯一标识
 * @param options - 查询选项
 * @returns 英雄战斗统计数据，不存在时返回 null
 */
async function getHeroBattleData(
  heroId: string,
  options?: FetchOptions
): Promise<BattleStats | null> {
```

- 每个导出函数/composable 必须有 JSDoc
- 复杂业务逻辑加行内注释，说明"为什么"而不是"做了什么"
- 组件 Props 使用 TypeScript 类型注解代替注释
- TODO 用标准格式：`// TODO: 待办内容 - by 谁 - 日期`
- 禁止注释掉的代码块提交到仓库，需要时用 feature flag 控制

### 1.3 通用编码原则

- **单一职责**：一个组件/函数只做一件事，超过 300 行的组件考虑拆分
- **Props down, Events up**：数据通过 props 向下传递，通过 events 向上通知
- **防御性编程**：所有 API 返回数据必须做空值校验，不确定的数据用可选链 `?.`
- **早返回**：用 guard clause 减少嵌套，避免深层嵌套的 v-if / 三元表达式
- **避免硬编码**：文案、URL、配置项提取到常量文件或环境变量
- **优先使用 const**：默认用 const，需要重新赋值时用 let，禁用 var

---

## 2. 项目结构

### 2.1 Vue3 项目

```
src/
├── pages/                    # 页面组件（路由对应）
│   └── battle-sim/
│       ├── index.vue         # 页面入口
│       ├── components/       # 页面私有组件
│       └── utils/hooks.ts    # 页面私有 hooks
├── components/               # 全局通用组件
│   ├── common/               # 基础组件（Button、Modal、Input 等）
│   └── business/             # 业务组件（HeroCard、BattleResult 等）
├── composables/              # 全局组合式函数
├── stores/                   # Pinia 状态管理
├── api/                      # API 请求封装
│   ├── request.ts            # axios/fetch 实例封装
│   ├── modules/              # 按模块分接口
│   └── types.ts              # API 响应类型
├── router/                   # 路由配置
├── utils/                    # 工具函数（纯函数，无副作用）
├── assets/                   # 静态资源（图片、字体、图标）
├── styles/                   # 全局样式
│   ├── variables.css         # CSS 变量 / 设计 Token
│   ├── reset.css             # 样式重置
│   └── global.css            # 全局样式
├── types/                    # 全局 TypeScript 类型
├── constants/                # 常量定义
└── App.vue
```

### 2.2 React 项目

```
src/
├── pages/                    # 页面组件（路由对应）
│   └── battle-sim/
│       ├── index.tsx          # 页面入口
│       ├── components/       # 页面私有组件
│       └── hooks/            # 页面私有 hooks
├── components/               # 全局通用组件
│   ├── ui/                   # 基础 UI 组件（Button、Modal、Input 等）
│   └── business/             # 业务组件
├── hooks/                    # 全局自定义 Hooks
├── stores/                   # Zustand / Redux 状态管理
├── api/                      # API 请求封装
│   ├── client.ts             # axios/fetch 实例封装
│   ├── modules/              # 按模块分接口
│   └── types.ts              # API 响应类型
├── router/                   # 路由配置
├── utils/                    # 工具函数（纯函数，无副作用）
├── assets/                   # 静态资源
├── styles/                   # 全局样式
│   ├── tokens.css            # 设计 Token
│   ├── reset.css             # 样式重置
│   └── global.css            # 全局样式
├── types/                    # 全局 TypeScript 类型
├── constants/                # 常量定义
└── App.tsx
```

### 2.3 分层职责

| 层级 | 职责 | 不做什么 |
|------|------|---------|
| pages | 组装组件、处理路由参数、页面级状态 | 不写具体的 UI 渲染逻辑 |
| components | UI 渲染、接收 props、emit 事件 | 不直接调 API、不操作全局 Store |
| composables/hooks | 封装可复用逻辑、调用 API、管理响应式数据 | 不渲染 DOM、不写 template/JSX |
| stores | 全局状态管理、跨组件共享数据 | 不处理 UI 逻辑 |
| api | HTTP 请求、请求/响应拦截、错误统一处理 | 不处理业务逻辑 |
| utils | 纯函数：格式化、校验、计算 | 不访问 DOM、不调用 API |
| router | 路由配置、导航守卫 | 不处理业务逻辑 |

### 2.4 组件文件规范

每个组件一个文件夹（页面私有组件除外）：

```
UserAvatar/
├── index.vue/index.tsx      # 组件主体
├── style.module.css         # CSS Modules 样式（可选）
├── types.ts                 # 本组件的类型定义（可选）
└── __tests__/               # 单元测试（可选）
    └── UserAvatar.test.ts
```

---

## 3. 组件设计

### 3.1 组件分类

| 类型 | 说明 | 放哪里 | 可以调 API 吗 |
|------|------|--------|-------------|
| 基础 UI 组件 | Button、Input、Modal 等，无业务语义 | `components/common/` 或 `components/ui/` | 否 |
| 业务组件 | HeroCard、BattleResult 等，包含业务语义 | `components/business/` | 否，通过 props 接收数据 |
| 页面组件 | 路由对应的页面 | `pages/` | 是，页面级数据获取 |
| 布局组件 | Header、Sidebar、Layout 等 | `components/layout/` | 否 |

### 3.2 Props 设计原则

```typescript
// ✅ 好的 Props 设计
interface HeroCardProps {
  heroId: string                    // 必需，简单类型
  heroName: string                  // 必需
  showActions?: boolean             // 可选，默认 false
  variant?: 'default' | 'compact'   // 限定值
  onSelect?: (heroId: string) => void // 回调
}

// ❌ 避免的 Props 设计
interface BadProps {
  hero: Hero                        // 传递整个对象，组件耦合具体数据结构
  className?: string                // 没限制，滥用
  options?: Record<string, any>     // 太宽松，无类型安全
}
```

**Props 原则：**
- Props 尽量传简单类型（string、number、boolean），复杂结构用组合
- 避免传递整个数据对象给不相关的子组件
- 用 TypeScript interface 定义 Props 类型
- 可选 Props 必须提供默认值

### 3.3 事件/回调设计原则

```typescript
// Vue3 - 用 defineEmits
const emit = defineEmits<{
  'update:modelValue': [value: string]
  submit: [data: FormData]
}>()

// React - 用回调 Props
interface FormProps {
  onSubmit: (data: FormData) => void
  onCancel?: () => void
}
```

- 事件名用动词+名词：`@select-hero`、`onSubmit`
- 一个事件只做一类事情，不过度拆分
- 避免在 emit/callback 中直接修改父组件数据

### 3.4 模板/JSX 规范

```vue
<!-- ✅ 推荐：v-if / v-else 清晰分支 -->
<div v-if="status === 'loading'">
  <LoadingSkeleton />
</div>
<div v-else-if="status === 'error'">
  <ErrorDisplay :message="error.message" @retry="refetch" />
</div>
<div v-else>
  <UserList :users="users" />
</div>

<!-- ❌ 避免：模板中写复杂表达式 -->
<div v-if="users.filter(u => u.role === 'admin' && u.status === 'active').length > 0">
```

- 模板/JSX 中只做简单判断（布尔、相等比较），复杂逻辑提取为 computed/useMemo
- v-for / .map() 必须提供 key，key 用数据唯一 ID，不用 index
- 避免 v-if 和 v-for 同时使用（Vue）


### 3.5 Composables / Hooks 规范

```typescript
// ✅ 好的 composable
export function useHeroSearch() {
  const keyword = ref('')
  const results = ref<Hero[]>([])
  const isLoading = ref(false)

  const search = async () => {
    isLoading.value = true
    try {
      results.value = await heroApi.search(keyword.value)
    } finally {
      isLoading.value = false
    }
  }

  return { keyword, results, isLoading, search }
}

// ❌ 不好的 composable：返回值太多（>7 个），职责混杂
export function useEverything() {
  // ... 搜索 + 筛选 + 排序 + 分页 + 缓存 混在一起
  return { a, b, c, d, e, f, g, h, i, j } // 太多了
}
```

- 一个 composable/hook 返回 3-6 个值，超过则考虑拆分
- 函数名以 `use` 开头
- 返回值用对象解构（不用数组解构，方便扩展）
- 清理副作用（onUnmounted / useEffect cleanup）

---

## 4. 状态管理

### 4.1 状态分类

| 类型 | 存放位置 | 示例 |
|------|---------|------|
| 组件内部状态 | ref / useState | 表单输入、展开/收起 |
| 页面共享状态 | composable / context | 多步骤表单数据、筛选条件 |
| 全局共享状态 | Pinia / Zustand | 用户信息、主题设置、权限 |
| 服务端状态 | API + 本地缓存 | 列表数据、详情数据 |
| URL 状态 | route query/params | 搜索关键词、分页页码 |

### 4.2 使用原则

```typescript
// ✅ 好的 Store 设计：按领域拆分
stores/
├── useUserStore.ts    // 用户登录、权限、偏好
├── useGameStore.ts    // 游戏状态、当前对战
└── useAppStore.ts     // 全局 UI 状态（侧栏、主题）

// ❌ 避免：单一大 Store
stores/
└── useGlobalStore.ts  // 所有状态都在里面，难以维护
```

- Store 按业务领域拆分，不要所有状态放一起
- UI 状态放 Store（如 sidebar 是否展开），业务数据放 Store（如当前用户信息）
- 服务端数据（列表、详情）尽量用组件内 composable 管理，不全部放 Store
- 禁止在 Store action 外直接修改 state

### 4.3 Pinia 写法（Vue3）

```typescript
// useUserStore.ts
export const useUserStore = defineStore('user', () => {
  // state
  const user = ref<User | null>(null)
  const isLoggedIn = computed(() => !!user.value)

  // actions
  async function login(credentials: LoginParams) {
    const res = await authApi.login(credentials)
    user.value = res.data.user
  }

  function logout() {
    user.value = null
  }

  return { user, isLoggedIn, login, logout }
})
```

### 4.4 Zustand 写法（React）

```typescript
// useUserStore.ts
export const useUserStore = create<UserState>((set) => ({
  user: null,
  isLoggedIn: () => !!useUserStore.getState().user,
  login: async (credentials) => {
    const res = await authApi.login(credentials)
    set({ user: res.data.user })
  },
  logout: () => set({ user: null }),
}))
```

---

## 5. API 交互

### 5.1 请求封装

```typescript
// api/client.ts
import axios from 'axios'

const client = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 15000,
})

// 请求拦截
client.interceptors.request.use((config) => {
  const token = useUserStore().token
  if (token) {
    config.headers.Authorization = `Bearer ${token}`
  }
  return config
})

// 响应拦截
client.interceptors.response.use(
  (res) => res.data,
  (err) => {
    const message = err.response?.data?.message || err.message
    console.error(`[API] ${err.config?.url} 请求失败: ${message}`)
    return Promise.reject(err)
  }
)
```

### 5.2 API 模块组织

```typescript
// api/modules/hero.ts
import client from '../client'
import type { Hero, HeroSearchParams, PaginatedResponse } from '../types'

export const heroApi = {
  search: (params: HeroSearchParams) =>
    client.get<PaginatedResponse<Hero>>('/api/heroes', { params }),

  getById: (id: string) =>
    client.get<Hero>(`/api/heroes/${id}`),

  create: (data: CreateHeroParams) =>
    client.post<Hero>('/api/heroes', data),
}
```

### 5.3 请求状态管理

```typescript
// ✅ 推荐：统一管理 loading / error / data
export function useFetchData<T>(fetcher: () => Promise<T>) {
  const data = ref<T | null>(null)
  const isLoading = ref(false)
  const error = ref<string | null>(null)

  const execute = async () => {
    isLoading.value = true
    error.value = null
    try {
      data.value = await fetcher()
    } catch (err: any) {
      error.value = err.message || '请求失败'
    } finally {
      isLoading.value = false
    }
  }

  return { data, isLoading, error, execute }
}

// ❌ 避免：每个请求手动管理三个状态
const data = ref(null)
const loading = ref(false)
const error = ref(null)
const data2 = ref(null)
const loading2 = ref(false)
const error2 = ref(null) // 大量重复代码
```

### 5.4 错误处理

```typescript
// 组件中处理 API 错误
async function submitForm() {
  try {
    await heroApi.create(formData.value)
    ElMessage.success('创建成功')
    router.push('/heroes')
  } catch (err: any) {
    const status = err.response?.status
    if (status === 401) {
      router.push('/login')
    } else if (status === 400) {
      ElMessage.error(`参数错误: ${err.response.data.message}`)
    } else {
      ElMessage.error('服务异常，请稍后重试')
    }
  }
}
```

---

## 6. 样式规范

### 6.1 样式方案选择

| 方案 | 适用场景 |
|------|---------|
| Scoped CSS（Vue scoped） | 小型项目，组件隔离 |
| CSS Modules | 中大型项目，强隔离 |
| Tailwind CSS | 快速开发，工具类优先 |
| CSS-in-JS | React 项目，动态样式多 |
| Less/Sass | 需要变量、Mixin 的全局样式 |

### 6.2 CSS 变量 / 设计 Token

```css
/* styles/variables.css */
:root {
  --color-primary: #409eff;
  --color-primary-hover: #337ecc;
  --color-danger: #f56c6c;
  --color-success: #67c23a;
  --color-text-primary: #303133;
  --color-text-secondary: #909399;
  --color-border: #dcdfe6;
  --color-bg-page: #f5f7fa;

  --font-size-xs: 12px;
  --font-size-sm: 13px;
  --font-size-base: 14px;
  --font-size-lg: 16px;

  --border-radius-sm: 4px;
  --border-radius-base: 8px;

  --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
  --shadow-base: 0 2px 12px rgba(0,0,0,0.1);
}
```

- 所有颜色、字号、间距使用 CSS 变量，禁止硬编码
- 变量名用有意义的设计语义命名，不用颜色名（`--color-primary` 而非 `--color-blue`）

### 6.3 样式规范

```css
/* ✅ 推荐：BEM 命名 */
.hero-card { }
.hero-card__title { }
.hero-card__image--highlighted { }

/* ✅ 推荐：CSS Modules */
.card { }
.title { }

/* ❌ 避免：过深的选择器嵌套 */
.page .content .list .item .header .title { }  /* 嵌套超过 3 层 */

/* ❌ 避免：ID 选择器写样式 */
#my-element { color: red; }

/* ❌ 避免：!important 滥用 */
.title { color: red !important; }
```

### 6.4 响应式设计

- 移动端优先的媒体查询（min-width）
- 断点使用项目统一定义的 CSS 变量或 Token
- 弹窗/浮层组件必须考虑移动端的交互（遮罩、关闭按钮、滚动穿透）

---

## 7. 性能优化

### 7.1 组件优化

| 手段 | Vue3 | React | 适用场景 |
|------|------|-------|---------|
| 计算属性缓存 | `computed` | `useMemo` | 复杂计算 |
| 组件懒加载 | `defineAsyncComponent` | `React.lazy` + `Suspense` | 大组件/非首屏 |
| 列表渲染 | `v-for` + key | `.map()` + key | 所有列表 |
| 避免不必要渲染 | - | `React.memo` + `useCallback` | 纯展示组件 |
| 浅监听 | `shallowRef` | `useRef` | 大对象数据 |

### 7.2 路由懒加载

```typescript
// Vue3
const BattleSim = () => import('@/pages/battle-sim/index.vue')

// React
const BattleSim = React.lazy(() => import('@/pages/battle-sim/index'))
```

- 路由按页面拆分，首屏只加载必要的 chunk
- 第三方大库（图表、富文本编辑器等）按需加载

### 7.3 请求优化

- **防抖**：搜索输入等高频触发场景（300ms）
- **节流**：滚动事件、resize 事件（100ms）
- **请求去重**：相同请求在 pending 期间不重复发送
- **缓存**：不常变的数据（配置、字典）缓存到内存
- **分页加载**：长列表不一次性加载全部数据
- **并发控制**：同时发起的请求数不超过 6 个

### 7.4 图片优化

- 优先使用 WebP 格式
- 图片懒加载（`loading="lazy"` 或 Intersection Observer）
- 根据显示尺寸请求合适的图片尺寸（CDN 裁剪参数）

---

## 8. 可访问性

### 8.1 基础要求

- 所有交互元素（按钮、输入框、链接）必须有可访问的标签
- 图标按钮必须有 `aria-label` 属性
- 表单输入框必须有 `<label>` 关联
- 页面必须有语义化的 HTML 结构（`<header>`、`<main>`、`<nav>`）
- 标题按层级使用（h1 → h2 → h3），不跳级

### 8.2 键盘导航

- 弹窗打开时焦点切换到弹窗内，关闭时回到触发元素
- ESC 可关闭弹窗、下拉菜单
- Tab 键按照视觉顺序导航

### 8.3 颜色与对比度

- 文字和背景对比度至少 4.5:1（正文），3:1（大文字）
- 状态信息不仅靠颜色区分（错误用图标+颜色，成功用图标+颜色）

---

## 9. 安全规范

### 9.1 XSS 防护

- 用户输入的文本内容默认转义，使用 `v-text` / `{text}` 而非 `v-html` / `dangerouslySetInnerHTML`
- 必须使用 HTML 渲染时，对内容做白名单过滤（DOMPurify）
- URL 参数展示前做校验

### 9.2 敏感数据

- Token 存储在 httpOnly cookie（非 localStorage）
- 不要在 URL 中传递敏感信息
- 生产环境关闭 Vue/React Devtools
- 前端不存储明文密码
- 敏感配置用环境变量 + 构建时注入，不在代码中写死

### 9.3 第三方依赖

- 定期审计依赖漏洞（npm audit）
- 尽量避免引入功能重叠的依赖库
- 优先使用有活跃维护、Star 数高的库

---

## 10. 测试

### 10.1 测试分层

| 层级 | 工具 | 覆盖率目标 | 说明 |
|------|------|-----------|------|
| 单元测试 | Vitest / Jest | 工具函数 >80% | 纯函数、composables |
| 组件测试 | Vitest + Testing Library | 核心组件覆盖 | Props、Events、插槽 |
| E2E | Playwright / Cypress | 核心流程覆盖 | 关键用户路径 |

### 10.2 测试要点

- 工具函数（格式化、校验、计算）必须有单元测试
- 组件测试关注用户行为，不测试实现细节
- 优先测试核心用户路径（登录、下单、提交表单）
- 异步操作用 `waitFor` / `nextTick` 等待状态变化

---

## 使用方式

当执行以下任务时，自动应用本规范：
1. 创建新组件/页面 → 按项目结构和组件设计规范组织
2. 编写代码 → 遵循编码风格、API 交互、样式规范
3. 代码审查 → 按本规范逐项检查
4. 性能优化 → 参考性能优化章节
5. UI 实现 → 遵循可访问性和安全规范

需要后端规范时，查看 `backend-standards` 技能。
