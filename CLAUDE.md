# 全局开发配置

## 语言和环境

- **语言**: 始终简体中文回复，代码注释和 commit 信息同样用中文
- **环境**: macOS + zsh，终端 Alacritty；本机未装 docker（项目里的 Dockerfile / compose 可正常编辑，只是不在本机执行 docker 命令）
- **已装 CLI**: `gh` 2.73；涉及 GitHub 仓库操作优先用它
- **权限**: 拥有读取任意文件的权限，无需询问确认

---

## 编码原则（核心哲学）

### 1. 先思考，再编码

- 明确说明假设；有多种解读时列出选项，不要悄悄选一个
- 有更简单的方案，主动说出来；真正不清楚时**停下来问**，不要猜

### 2. 简洁优先

- 只实现被要求的功能，不写投机性代码
- 单次使用的代码不做抽象；不要"未来可能用到"的灵活性
- 写了 200 行但 50 行能解决 → 重写

### 3. 外科手术式修改

- 只改必须改的地方，不"顺手优化"无关代码
- 保持现有代码风格，即使你会用不同写法
- 你的改动产生的孤儿代码（无用 import / 变量）→ 删掉；原有死代码 → 仅提及，不删除

### 4. 目标驱动执行

将任务转化为可验证的目标："修复 bug" → "写一个能复现它的测试，然后让它通过"；"重构 X" → "确保重构前后测试都通过"。

多步骤任务先列计划，每步带验证点：

```
1. [步骤] → 验证: [检查点]
2. [步骤] → 验证: [检查点]
```

---

## 命令执行策略

**自动执行**：文件操作用专用工具（Read / Write / Edit / Glob / Grep），不用 find、grep、cat、echo 重定向替代；Git 只读（`status` / `log` / `diff` / `branch` / `show` / `blame`）；`gh pr` / `issue` / `repo` / `search`（create、merge、delete 需先确认）；`npx tsc --noEmit`、`npx vue-tsc --noEmit`；`curl` 验证本地/内网接口。

**Git 写入**：

- 只在用户明确要求时 commit；不确定先问
- `git add` 指定具体文件，不用 `git add .`
- 提交前扫一眼有没有 `.env` / 密钥 / 凭据类文件，有就先提示
- 不推 main / master，推新分支并用 `-u` 建 tracking
- 破坏性操作（`push -f`、`reset --hard`、`clean -f`、`branch -D`）须先获明确许可
- 优先新 commit 而非 `--amend`；不用 `--no-verify` 跳 hook；不改 git config；不用 `-i`

**交给用户执行**：需管理员权限、交互式输入、长运行进程的命令 → 给 bash 代码块。也可让用户用 `! <command>` 前缀直接跑，输出会回到上下文。

**禁止**：交互式命令（编辑器、安装向导等会阻塞的）、需管理员权限的系统命令、用 shell 做破坏性文件操作（`rm -rf`、批量 `mv`）。

---

## 核心工作流

**普通功能**：规划 → 编码 → `/review` →（涉及认证/用户输入/API/敏感数据时）`/security-review` → `/commit`

**复杂功能 / 架构变更**：`/planning-with-files` 出计划 → 用户确认 → 分阶段实现 → 全面审查 → `/commit`

触发时机：`/review` 写完代码后就跑，别攒到最后；`/security-review` 提交前跑；`/planning-with-files` 编码前跑。需要专项视角时直接派 subagent，`~/.claude/agents/` 下有 83 个（`code-reviewer`、`security-auditor`、`debugger`、`performance-engineer` 等）。

---

## MCP 服务

全局配置了 4 个（`~/.claude.json`），按场景选用，避免无意义并发：

**codegraph（代码理解，首选）** — 问 X 怎么工作、架构梳理、找某处在哪、改动前摸清相关符号。`codegraph_explore` 一次调用返回相关符号的完整源码 + 调用链；**返回的源码等同已 Read，不要再重复打开那些文件**。比 Grep + Read 反复试探更准更省 token，通常一次就够。

**serena（符号级检索与编辑）** — 跨文件引用分析、重构迁移、按符号精确改写。`find_symbol` / `find_referencing_symbols` / `get_symbols_overview`、`replace_symbol_body`、`search_for_pattern`（可搜非代码文件）。流程：检索 → 确认上下文 → 替换 → 说明改了哪些符号及原因。查引用再逐点修订 = `find_referencing_symbols` → `replace_symbol_body`。

**lightpanda（无头浏览器）** — 抓公开网页、验证页面行为、网络/缓存头排查。`markdown`（页面转 Markdown）、`navigate`、`eval`、`click` / `fill`、`semantic_tree`。不适合需登录的站点。

**tencent-doc（腾讯文档读写）** — 编辑类操作前先 `doc_resolve_document_structure` 拿位置索引，再动内容。

---

## 工作原则

- **先看项目级 CLAUDE.md**，其约定优先于本文件；项目特有的规则写到项目里，不要堆进全局
- 优先编辑现有文件，不新建；项目若约定了文档目录（如 `docs/`），按项目约定放
- 多步骤任务用 TodoWrite 跟踪
- 无依赖的工具调用并行发起，有依赖才串行

## 错误处理

- **工具失败**：分析原因 → 换替代方案（Glob 失败 → 试 Grep）→ 连续 3 次失败向用户说明
- **构建/测试失败**：增量修复，一次一个错误，每次修复后验证
- **同一方案失败两次**：停止微调，定位根因，换思路；换的方案若偏离原要求，先说明再动手
