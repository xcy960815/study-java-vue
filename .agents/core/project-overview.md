# 项目概览

## 项目用途

`study-java-vue` 是面向 Spring Boot 学习/后台管理系统的 Vue 3 前端，包含 CRUD 系统管理页面、监控/报表页面、文件上传、商品与订单工作流、Java 虚拟线程实验页以及 DeepSeek AI 对话/模型视图。

## 姊妹仓库布局

三端位于 `/Users/opera/Documents/my-repositories/`：

- `study-java`：Spring Boot 后端（Maven），是控制器签名、权限注解与 DTO/VO 字段名的真相来源。
- `study-java-vue`（本仓）：Vue 3 + Element Plus + Pinia 原版前端。
- `study-java-react`：React 19 + Ant Design 6 + Zustand + Vite 7 姊妹前端，与本仓保持核心行为对齐。

涉及接口契约或跨端功能时，直接查阅对应姊妹仓库源码，不要猜测。

## 运行形态

- 本地开发通过 Vite 启动，从 `env/` 读取模式环境变量（`env/.env.daily`、`env/.env.pre`、`env/.env.prod`）。
- 构建产物输出至 `dist/`。
- Docker 使用 Node 18 运行 `pnpm run build:prod`，再由 Nginx 托管 `dist/`。

## 主要目录

- `src/main.ts`：创建 Vue 应用并挂载全局组件、Pinia、权限指令插件和 Router。
- `src/App.vue`：根路由出口。
- `src/router/`：静态路由、认证守卫与动态路由加载。
- `src/store/`：Pinia stores（`login`、`notification`、`system`、`user`）。
- `src/apis/`：按功能域分组的强类型 API 包装（`system/`、`goods`、`order`、`report`、`server-monitor`、`deepseek`、`lab`、`upload`、`login`）。
- `src/utils/`：请求拦截器、路由构建、AI 核心工具、Token、WebSocket、通知、订单工作流、仪表盘统计、HTML 净化等。
- `src/composables/`：组合式函数（权限、加密、异步状态、登录动画、AI 会话与补全等）。
- `src/components/`：公共组件、布局外壳、SVG/Icon 封装、AI 对话 UI。
- `src/views/`：按业务域组织的页面组件。
- `src/assets/`：样式、图片与 SVG 图标源。
- `src/plugins/`：应用插件及 Vite 插件（含 `file-structure.ts`）。
- `types/`：API DTO/VO、Store、路由元信息与 AI 的全局 TypeScript 声明。
- `env/`：按模式区分的 Vite 环境变量文件。
- `public/`：静态资源；`public/file-structure.json` 为自动生成文件。

## 页面域（以当前 `src/views/` 为准）

- 认证与账户：`login`、`register`、`password`、`user/info`
- 工作台与错误页：`dashboard`、`error`
- 系统管理：`system/menu`、`system/user`、`system/role`、`system/data-dictionary`
- 监控与报表：`monitor/server`、`monitor/report`
- 业务与实验：`goods`、`goods/category`、`order`、`file-upload`、`lab/virtual-thread`
- AI 集成：`deepseek/chat`、`deepseek/models`（配合 `src/components/ai-chat/**`）

## 生成物与外部产物

禁止手动编辑：

- `node_modules/`、`dist/`、`dist-ssr/`、`coverage/`、`*.tsbuildinfo`
- `public/file-structure.json`（由 `src/plugins/file-structure.ts` 生成）
- `visualizer.html`（开发/daily 构建由 Rollup visualizer 生成）
- `auto-imports.d.ts`、`components.d.ts`（自动导入/注册生成）

## 关键配置文件

- `package.json`：脚本、依赖、`packageManager` 与 Volta Node 版本。
- `pnpm-lock.yaml`：通过 `pnpm` 维护，禁止手改。
- `vite.config.ts`：环境变量加载、代理、别名、SVG sprite、Element Plus 自动导入、分包与目录树插件。
- `vitest.config.ts`：合并 Vite 配置并使用 `jsdom` 环境。
- `tsconfig*.json`：TS 项目引用与路径别名。
- `Dockerfile`、`nginx.conf`、`docker-compose.yml`：容器构建与托管。
- `.husky/*`、`commitlint.config.cjs`、`changelog-config.cjs`：预提交格式化、提交信息校验与 changelog 生成。
