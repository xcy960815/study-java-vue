# 架构说明

## 启动流程

`src/main.ts` 引入全局样式、Element Plus 暗色 CSS 变量、SVG sprite 注册、Pinia、router、全局组件和权限插件，启动加载进度模拟后挂载 `App.vue` 到 `#app`。

主要装配项：

- `registerGlobalComponents`：注册 `HandleTooBar` 和 `Icon`。
- `store`：安装 `pinia-plugin-persistedstate` 的 Pinia 实例。
- `permission`：全局 `v-hasPermi` 指令。
- `router`：Vue Router hash-history 路由实例。

## 路由与认证

- 静态路由定义在 `src/router/routes.ts`；路由实例与守卫在 `src/router/index.ts`。
- 白名单路径：`'/login'`、`'/register'`。
- `beforeEach` 启动 NProgress、更新标签页图标、检查 token、拉取用户信息，并一次性加载后端下发的动态路由。
- 后端菜单来自 `src/apis/system/menu.ts#getRoutes`。
- `src/utils/build-route.ts` 使用 `import.meta.glob('@/views/**/*.vue')` 将 `StudyJavaSysMenuVo[]` 映射为路由记录。
- 动态路由 `component` 值必须指向 `src/views/**` 下文件；含 `layout` 时映射为 `src/components/layout/index.vue`。
- `redirectRoutes` 在动态路由挂载后追加 `/404` 与通配兜底路由。

## 事件总线

`src/utils/event-emits.ts` 定义强类型事件：

- `token-invalid`：重置状态并跳转登录页。
- `login`：跳转目标页或 `BASE_REDIRECT_PATH`。
- `logout`：重置状态并跳转登录页。
- `get-routes`：拉取并注册动态路由。

跨模块认证/路由重置统一走事件总线，不在页面中复制跳转与清理逻辑。

## 状态管理（Pinia）

从 `src/store/index.ts` 导出：

- `useUserInfoStore`：用户信息、权限列表与加载态；`getUserInfo()` 调用用户接口。
- `useSystemInfoStore`：动态路由标志、后端路由树、菜单折叠态、历史记录与 keep-alive 列表。
- `useLoginStore`：登录相关状态。
- `notification` 模块（`src/store/modules/notification.ts`）：通知状态。

修改 Store state 结构时，须同步更新 `types/store/**`。

## HTTP API 层

- `src/utils/request.ts` 创建共享 Axios 实例，`baseURL` 为 `import.meta.env.VITE_API_DOMAIN_PREFIX`（开发期由 Vite proxy 重写）。
- 请求拦截器对非 `/login` 请求附加 `Authorization: Bearer <token>`。
- 响应拦截器返回 `response.data`。
- 401 且匹配 `loginEnum.InvalidToken` 时触发 refresh-token 流程，并排队重放并发请求；刷新失败则触发 `token-invalid`。
- 其他错误由拦截器统一通过 `ElMessage` 提示并 `Promise.reject(error)`。

`src/apis/**` 中的接口函数应保持薄封装：拼路径、传强类型参数/载荷、返回强类型业务数据。

## 权限指令

- 全局指令 `v-hasPermi` 实现在 `src/plugins/permission.ts`，判断逻辑委托 `src/composables/usePermission.ts`。
- 任意权限满足：`v-hasPermi="['system:user:add']"`；全部满足：`v-hasPermi.all="[...]"`。

## 布局

`src/components/layout/index.vue` 提供认证后主外壳：左侧菜单（`layout/menu/**`）、顶栏（`layout/header/**`）、主内容区（`el-config-provider` 包裹 `<router-view>` 与 `keep-alive`）。`/password` 路由通过传入 `content` prop 复用布局。

## AI 对话分层

- UI：`src/components/ai-chat/**`
- 会话状态：`src/composables/useAiChatSession.ts`
- DeepSeek/OpenAI 风格适配器：`src/composables/useCompletions.ts`
- 核心抽象：`src/utils/completions-core.ts`
- 传输层：`src/utils/fetch-openai-transport.ts`、`src/utils/fetch-event-source.ts`
- 内存会话存储：`src/utils/ai-in-memory-conversation-store.ts`
- Token 计数与请求构造：`src/utils/ai-token-counter.ts`、`src/utils/ai-gpt-request.ts`
- 响应组装与内容转换：`src/utils/ai-gpt-response-assembler.ts`、`src/utils/ai-content-transformer.ts`、`src/utils/ai-error.ts`

`CompletionsCore` 负责取消、超时、传输、token 计数与会话存储；`Completions` 负责请求体构造、流式/非流式补全与写回助手消息。

## 扩展点

- **新页面**：在 `src/views/**` 下创建 `.vue` 文件，并在 `src/router/routes.ts` 添加静态路由或确认后端菜单 `component` 与 `buildRoute` 路径匹配。
- **新 API 域**：新增 `src/apis/<domain>.ts`，在 `src/apis/index.ts` 导出，并在 `types/apis/**` 补充 DTO/VO。
- **新 Store 模块**：新增 `src/store/modules/<name>.ts`，在 `src/store/index.ts` 导出，并更新 `types/store/**`。
- **新 SVG 图标**：放入 `src/assets/svg-icons/`，插件自动注册为 `icon-[name]`。
- **新 AI 能力**：优先扩展既有 transport / core / completions 分层，避免把 `fetch` 逻辑硬塞进组件。
