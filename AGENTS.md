# study-java-vue AI 协作入口

本文件是后续 AI 进入 `study-java-vue` 时的薄入口与规则索引。长期执行规则、架构边界和稳定知识放在 `.agents/`。

## 项目定位与事实

- **定位**：Vue 3 + Vite 5 + TypeScript 单页后台管理系统前端。
- **核心技术栈**：Vue 3、Vue Router 4（hash history）、Pinia + `pinia-plugin-persistedstate`、Element Plus、Icon Park、TailwindCSS 3 / Less / Sass、Axios、ECharts、STOMP/WebSocket、Vitest + `@vue/test-utils` + jsdom。
- **包管理与 Node**：`pnpm`（`packageManager: pnpm@10.33.0`），`package.json` Volta 固定 Node `18.20.4`。
- **运行形态**：本地 Vite dev server（`env/.env.daily` / `env/.env.pre` / `env/.env.prod`），生产构建输出 `dist/` 由 Nginx/Docker 托管。
- **关联姊妹仓**（位于 `/Users/opera/Documents/my-repositories/`）：
  - `study-java`：Spring Boot 3 + Maven 后端，是控制器参数、权限注解、DTO/VO 字段名的真相来源。其 `docker-compose.yml` 创建 `study-java-network` 及 MySQL/Redis/后端；本仓库 compose 仅运行 Vue 容器并加入该网络。
  - `study-java-react`：同一后端的 React 19 + Ant Design 6 + Zustand 姊妹前端，跨端移植功能时应核对两侧接口层行为一致性。
- **重要脚本现状**：当前 `package.json` **无 `lint` 脚本**（存在 `stylelint.config.js` 但未挂 script）；单元测试用 `pnpm run test:unit`（watch）或 `pnpm exec vitest run`（单次运行）；类型检查用 `pnpm run type-check`。

## 先读什么

1. 先读与任务相关的 `.agents/core/` 规则文档。
2. 涉及命令、环境变量或部署时读 [.agents/core/development.md](.agents/core/development.md) 并核对 `package.json`。
3. 涉及路由、鉴权、Axios、Store、权限指令或 AI 对话时读 [.agents/core/architecture.md](.agents/core/architecture.md)。
4. 新增或修改测试时读 [.agents/core/verification.md](.agents/core/verification.md)。
5. 涉及后端契约不确定时，直接查看姊妹仓 `study-java` 源码，不要猜测。

## 规则索引

- [.agents/core/project-overview.md](.agents/core/project-overview.md)：项目用途、姊妹仓关系、目录地图与页面域。
- [.agents/core/architecture.md](.agents/core/architecture.md)：启动流程、动态路由、事件总线、Pinia、Axios 刷新队列、权限指令与 AI 对话分层。
- [.agents/core/development.md](.agents/core/development.md)：环境模式、开发/构建/预览/类型检查/格式化/Changelog 与 Docker 部署。
- [.agents/core/decision-gates.md](.agents/core/decision-gates.md)：可直接做 vs 须先确认、精简优先、极简代码洁癖与规则沉淀模板。
- [.agents/core/documentation-policy.md](.agents/core/documentation-policy.md)：`.agents/` 与 `docs/` 的文档归属规则。
- [.agents/core/verification.md](.agents/core/verification.md)：按改动风险分级的最小充分验证与 Vitest 规范。
- [.agents/standards/git-contribution-hygiene.md](.agents/standards/git-contribution-hygiene.md)：固定提交身份、禁止 AI 尾注、Merge commit、`pre-commit` 注意事项与推送回退。

## 默认工作方式

1. 定位功能域与最终页面/交互行为，先读直接相关文件，不只按文件名推断。
2. 查真实调用链：view/component → composable/store → `src/apis/**` → `src/utils/request.ts`（后端契约对照 `study-java`）。
3. 核上下游边界：`types/**` DTO/VO/Store 类型、动态路由 `component` 路径映射、权限指令 `v-hasPermi`、事件总线。
4. 写前先用 `rg` 查重，优先复用现有 `src/utils/`、`src/composables/`、`src/components/` 与 `src/apis/`。
5. 对照 [.agents/core/decision-gates.md](.agents/core/decision-gates.md) 判断是否需要先请用户确认。
6. 保持分层：`src/apis/**` 只做薄请求封装，`src/store/**` 管共享状态，`src/composables/**` 放可复用组合逻辑，AI 扩展复用 `CompletionsCore`/transport 层。
7. 做最小必要修改，不顺手重构无关模块。
8. 完成后按 [.agents/core/verification.md](.agents/core/verification.md) 运行最小充分验证；未配置的命令直接说明，不臆造脚本。
9. 未获用户明确授权，不执行提交、推送、合并或历史改写。

## 代码取舍

- **防过度防御**：几乎不会发生的边界或并发问题，先讲清概率并经用户确认后再加，严禁为“理论上更稳”私自膨胀代码。
- **入口单次校验**：外部数据（后端 API 响应、表单输入、动态路由菜单载荷、本地 Storage/URL 参数等）只在边界校验与收窄一次，内部靠 TypeScript 类型系统流转，禁止层层重复判断。
- **拒绝提前抽象**：单次使用的逻辑就近内联（至少 2 个长期真实调用方或隔离明确复杂性才抽 `composables/`、`utils/` 或公共组件），禁止无边界价值的换名/透传包装。
- **控制复杂度**：非必要不用 `try/catch`（禁止 `throw` + 紧邻 `catch` 当局部控制流；`src/utils/request.ts` 已在拦截器统一弹错并处理 token 刷新），能单函数清晰搞定的别硬拆；语义不同路径保持分开，不硬合带开关的函数。
- **严格类型与减法优先**：TS/JS 禁写 `any`（外部/错误边界收窄后消费），DTO/VO/Store 类型变更同步更新 `types/**`；改完默认追求相关代码变少，变多时必须是新的真实业务行为。

## 不要碰的内容

- 生成物与依赖目录：`node_modules/`、`dist/`、`dist-ssr/`、`coverage/`、`*.tsbuildinfo`、`public/file-structure.json`、`visualizer.html`、`auto-imports.d.ts`、`components.d.ts`。
- 锁文件：`pnpm-lock.yaml` 仅通过 `pnpm` 命令更新，禁止手改。
- 凭据与环境文件：`env/.env.*` 修改需谨慎，严禁将真实密钥、Token 或私钥写入代码、文档或提交说明。
- 动态路由约束：后端下发的动态路由 `component` 必须匹配 `src/views/**` 或 `layout`。
- 提交钩子：`.husky/commit-msg` 强制 Conventional Commits 格式，`.husky/pre-commit` 执行 `npm run format`（`pretty-quick --staged`），禁止私自删除或绕过。

## 交付要求

每次交付至少说明：

1. **改了什么**：涉及的页面、组件、API、Store、类型与测试文件。
2. **为什么这么改**：根因、取舍或与后端/姊妹仓的对齐点。
3. **做了哪些验证**：实际执行的命令与结果（如 `pnpm run type-check`、`pnpm exec vitest run`）。
4. **没有验证什么或还依赖哪些外部环境**：例如真实后端 API、WebSocket、DeepSeek 服务、缺失的 `lint` 脚本等。
