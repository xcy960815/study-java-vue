# Git 贡献与合并规则

本文件约束 `study-java-vue` 的提交身份、commit message、分支合并、Hooks 与 GitHub 推送通道。

未获用户明确授权时，严禁主动执行提交、推送、合并、tag 或历史改写。**授权提交不等于授权推送**。

## 固定提交身份

本项目提交身份统一为：

```text
xcy960815 <18763006837@163.com>
```

已获授权提交前核查：

```bash
git config user.name
git config user.email
git var GIT_AUTHOR_IDENT
git var GIT_COMMITTER_IDENT
```

若出现本机或临时身份，修正本仓库配置：

```bash
git config user.name xcy960815
git config user.email 18763006837@163.com
```

## 禁止 AI 协作者尾注

commit 只能归属于项目维护者本人，严禁在 commit message 中加入任何 AI 协作者或生成器尾注：

```text
Co-Authored-By: ...
Generated with ...
noreply@anthropic.com
cursoragent@cursor.com
```

推送前如需排查即将推送的提交：

```bash
git log origin/master..HEAD --format='%an <%ae>%n%cn <%ce>%n%B' \
  | rg -n 'Claude|claude|anthropic|Cursor|cursoragent|Co-Authored-By|Co-authored-by|Generated with'
```

无输出后再推送。

## 分支与 PR 合并

- 本仓库默认分支为 `master`。
- 分支合入 `master` 统一使用 **Merge commit**，保留源分支提交和合并节点：
  - GitHub PR 选择 **Create a merge commit**（或 `gh pr merge --merge`），不使用 Squash / Rebase merge。
  - 本地合并使用 `git merge --no-ff <分支名>`。
- 不为补提交图重写已发布历史或移动 tag。

## 本地 Hooks 与 Commitlint

- `.husky/pre-commit`：执行 `npm run format`（即 `pretty-quick --staged`，仅格式化暂存文件）。
  - 提交前须确保 PATH 包含 node/npm/pnpm；提交后务必检查 `git status`，防止误带入无关业务代码的格式化改动。
- `.husky/commit-msg`：正则校验 `^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert|wip)(\([a-z]+\))?: .+$`，随后执行 `npx --no -- commitlint --edit "$1"`（规则见 `commitlint.config.cjs`）。
- `.husky/post-commit`：当前内容已全部注释。
- 禁止私自删除或绕过 Husky 钩子；调整钩子或 commitlint 规则须先按 [decision-gates.md](../core/decision-gates.md) 确认。

## 推送通道与网络回退

当前 `origin` 使用 HTTPS 地址（`https://github.com/xcy960815/study-java-vue.git`）。常规推送：

```bash
git push origin master
```

遇到 HTTP/2 断流、握手超时或 `Failed to connect to github.com port 443` 时，按顺序临时回退（不修改全局配置）：

1. HTTPS HTTP/1.1 回退：

```bash
git -c http.version=HTTP/1.1 push origin master
```

2. 若本机已配置 GitHub SSH key/deploy key 且 HTTPS 持续不可达，可临时走 SSH over 443：

```bash
GIT_SSH_COMMAND="ssh -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=accept-new -o HostName=ssh.github.com -o Port=443" git push origin master
```

## 敏感信息防护

- 严禁在代码、文档或 commit message 中出现明文密钥、Token 或私钥。
- `env/.env.*` 涉及部署与代理配置，修改须确认。
