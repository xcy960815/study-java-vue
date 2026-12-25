# 开发与运行指南

## 环境要求

- Node.js `18.20.4`（`package.json` 的 `volta` 字段声明）。
- 包管理器：`pnpm`（`packageManager: pnpm@10.33.0`，锁文件 `pnpm-lock.yaml`）。

## 安装与本地开发

```sh
pnpm install
pnpm run dev       # Vite --mode daily
pnpm run dev:pre   # Vite --mode pre
pnpm run dev:prod  # Vite --mode prod
```

Vite 从 `env/.env.daily`、`env/.env.pre`、`env/.env.prod` 加载环境变量。开发代理在 `vite.config.ts` 中读取：

- `VITE_PORT`
- `VITE_BASE_URL`
- `VITE_API_DOMAIN_PREFIX`
- `VITE_API_SERVER_DOMAIN`
- `VITE_API_SERVER_DOMAIN_PREFIX`

## 构建与预览

```sh
pnpm run build       # daily 模式
pnpm run build:pre   # pre 模式
pnpm run build:prod  # prod 模式
pnpm run build-only  # 仅执行 vite build（无显式 mode）
```

产物输出至 `dist/`，开发/daily 构建可能额外生成 `visualizer.html`。

```sh
pnpm run preview
pnpm run preview:pre
pnpm run preview:prod
```

## 类型检查与测试

```sh
pnpm run type-check      # vue-tsc --build --force
pnpm run test:unit       # vitest（默认 watch 模式）
pnpm exec vitest run     # 单次运行，适合自动化校验
```

详见 [.agents/core/verification.md](verification.md)。

## 格式化与 Lint

```sh
pnpm run format          # pretty-quick --staged（仅格式化暂存文件）
```

`.prettierrc` 约定：无分号、单引号、100 列宽、2 空格缩进、ES5 尾逗号。

`.husky/pre-commit` 会执行 `npm run format`；注意不要误把无关业务文件的格式化改动混入提交。

当前仓库**没有 `lint` 脚本**，也没有根级 ESLint 配置文件；虽然存在 `stylelint.config.js`，但未配置对应 package script，切勿臆造 `pnpm run lint`。

## Changelog

```sh
pnpm run changelog
pnpm run changelog:first
```

基于 `conventional-changelog` 与 `changelog-config.cjs`。

## 部署

- 容器构建定义在 `Dockerfile`，运行期由 `nginx.conf` 托管 `dist/`。
- `.github/workflows/docker-build.yml` 在推送匹配 `v*` 的 tag 时构建并推送镜像。
