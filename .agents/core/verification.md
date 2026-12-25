# 验证规则

按改动风险选择最小充分验证；通过且无未解决风险时停止扩展。

## 命令清单（来自 `package.json`）

```sh
pnpm run type-check                  # vue-tsc --build --force
pnpm exec vitest run                 # 单次运行全部单元测试
pnpm exec vitest run <file>          # 定向运行单个测试文件
pnpm run test:unit                   # vitest（watch 模式）
pnpm run build:prod                  # 生产构建检查（需要时运行）
pnpm run format                      # pretty-quick --staged（仅格式化暂存文件）
```

注意：当前仓库**无 `lint` 脚本**，也未配置根级 ESLint / stylelint script，禁止臆造 `pnpm run lint`。

## 现有测试说明

Vitest 使用 `vitest.config.ts`（合并 Vite 配置，支持 `@`、`@utils`、`@apis` 等别名，环境为 `jsdom`）。当前已存在的测试文件包括：

- `src/composables/useAiChatSession.test.ts`
- `src/composables/useCompletions.test.ts`
- `src/utils/build-route.test.ts`
- `src/utils/dashboard-stats.test.ts`
- `src/utils/notification.test.ts`
- `src/utils/order-workflow.test.ts`
- `src/utils/random-id.test.ts`
- `src/utils/websocket.test.ts`

新增测试优先就近放置为 `*.test.ts`，不依赖真实后端、token、浏览器持久化状态或外部 AI 服务；mock Axios/API 边界与 Pinia/Router。

## 分级验证要求

- **纯文档修改（`AGENTS.md`、`.agents/`）**：检查 Markdown 相对链接有效、`git status --short` 范围准确、无敏感信息。
- **局部纯函数 / composable 修改**：运行对应 `pnpm exec vitest run <file>` + `pnpm run type-check`。
- **路由 / 权限 / Axios / Store / 订单 / AI 核心修改**：运行 `pnpm exec vitest run` + `pnpm run type-check`；若涉及 Vite/TS/环境变量/构建配置，按需补充 `pnpm run build:prod`。
- **页面 UI 修改**：运行 `pnpm run type-check`；说明手工验证路径（入口路由、登录态、操作步骤、预期状态）。
- **跨端接口变更**：核对 `study-java` 后端与 `study-java-react` 姊妹仓。

## 交付说明清单

最终交付至少包含：

- 改了什么。
- 为什么这么改。
- 做了哪些验证（实际命令与结果）。
- 没有验证什么或还依赖哪些外部环境（如后端 API、WebSocket、DeepSeek、缺失的 lint 脚本）。
