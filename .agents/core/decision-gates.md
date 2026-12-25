# 决策门槛

本文件是横切规则，适用于修 bug、新需求、样式调整、重构、文档维护与 review。

## 可以直接做

确认真实调用链后，以下改动通常可直接完成：

- 小范围 bug 修复，不改变业务语义、后端契约、权限指令语义或动态路由行为。
- 局部 UI 文案/布局调整，不影响公共布局壳、全局样式或公共组件 API。
- 补充单元测试、修复 TypeScript 类型错误、清理明显未使用的局部变量。
- 更新 `.agents/` 中已确认规则的措辞，不扩大规则边界。

直接做也必须在交付时说明影响范围和验证结果。

## 必须先提示用户确认

若用户未明确授权，遇到以下情况先说明影响与风险并等待确认：

### 业务行为、路由与状态

- 改变动态路由解析规则（`src/utils/build-route.ts`）、路由白名单或认证守卫逻辑（`src/router/index.ts`）。
- 改变 `useUserInfoStore` / `useSystemInfoStore` / `useLoginStore` 的持久化字段或结构。
- 改变订单工作流、支付幂等、通知推送或 AI 对话核心状态语义。

### 接口、鉴权与权限

- 修改 `src/utils/request.ts` 的请求头、响应解包、401 刷新队列或全局错误处理。
- 修改 `v-hasPermi` 指令或 `src/composables/usePermission.ts` 的权限语义。
- 修改 `src/apis/**` 对接的后端路径、HTTP 方法或 DTO/VO 契约（须同步对照 `study-java` 与 `study-java-react`）。

### 公共组件、样式与配置

- 修改公共组件（`src/components/layout/**`、`HandleTooBar`、`Icon`、`src/components/ai-chat/**`）的公开 props、emits、slots 或 `v-model` 约定。
- 修改全局样式、Element Plus 主题变量或 Tailwind/Less 根配置。
- 修改 `vite.config.ts`、`vitest.config.ts`、`tsconfig*.json`、`Dockerfile`、`nginx.conf`、`docker-compose.yml`、`.github/workflows/**`、`env/.env.*`。
- 修改 `.husky/`、`commitlint.config.cjs`、`package.json` 依赖或包管理器约定。

### 大范围删除、迁移与重构

- 删除大块业务页面或迁移 `src/apis/`、`src/store/`、`src/utils/`、`src/composables/` 的公共入口。
- 抽离新的跨模块基础抽象。

## 规则沉淀

发现值得沉淀的新规则时，可按以下格式提出建议；实际写入需获用户批准，纯审计或无关任务只报告建议，不为此暂停主任务：

```text
发现一个可能值得沉淀的新规则：
- 场景：
- 风险：
- 建议规则：
- 建议放入哪个 .agents 文件：
```

## 精简优先规则

- **防过度防御**：几乎不会发生的边界或并发问题，先讲清概率并经用户确认后再加，严禁为“理论上更稳”私自膨胀代码。
- **入口单次校验**：外部数据（API 响应、表单输入、后端菜单载荷、Storage/URL 参数）只在边界校验与收窄一次，内部靠 TypeScript 类型系统流转，禁止层层重复判空。
- **拒绝提前抽象**：只有一个明确调用方的逻辑留在当前 view/component/module 附近；至少 2 个长期真实调用方或隔离明确复杂性才抽 `composables/`、`utils/` 或公共组件。
- **控制复杂度**：非必要不用 `try/catch`（禁止 `throw` + 紧邻 `catch` 当局部控制流），能单函数清晰搞定的别硬拆。
- 不主动增加旧数据兼容分支、历史字段 fallback 或无根据默认值。
- 语义不同的路径保持分开，不为了形式统一硬合成带开关的函数。
- 仅单处使用的类型放进对应 `types/` 域名文件，不为此新建只导出单个类型的碎片文件。

## 极简代码洁癖规则

- 写新代码前必须先用 `rg` 搜索同目录与 `src/utils/`、`src/composables/`、`src/components/`、`src/apis/` 查重，严禁重复造轮子。
- 默认追求改动后相关代码总量减少；若变多，交付时必须说明新增代码承担的真实职责。
- 发现死代码、无效默认值、只做参数改名/透传的单次调用私有包装或未使用导入时，优先删除。
- 检查职责归属：`src/apis/**` 只做薄请求封装，`src/store/**` 管跨页共享状态，`src/composables/**` 管可复用组合逻辑，`src/utils/**` 放纯工具与传输核心，`src/views/**` 承载页面编排。直接涉及且迁移范围可控的错层方法应迁回正确位置并同步引用，不留空壳转发文件。
- 公共组件 props/emits/slots、composable 返回契约、工具函数与复杂业务规则应写表达真实业务语义的 JSDoc，不写重复函数名的注释；签名变化时同步更新。
