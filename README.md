# global prompts

Claude Code 和 Codex 的全局提示词配置。

| 文件 | 放置位置 | 作用范围 |
| --- | --- | --- |
| `CLAUDE.md` | `~/.claude/CLAUDE.md` | Claude Code 全部会话 |
| `AGENTS.md` | `~/.codex/AGENTS.md` | Codex 全部会话 |

两份内容大体对齐：语言约定、编码原则（先思考再编码 / 简洁优先 / 外科手术式修改 / 目标驱动）、命令执行边界、MCP 服务用途、错误处理。差异在各自工具链 —— Claude Code 侧写了 subagent 和 slash command，Codex 侧写了 skills、opsx 工作流和记忆系统。

## 直接拿去用之前

这两份是按一台具体机器的实配写的，抄过去大概率有部分条款落空：

- **环境假设**：macOS + zsh，未装 docker。换系统要改。
- **MCP 服务**：写死了 `codegraph`、`serena`、`lightpanda`、`tencent-doc`。你没装的话，对应段落就是死引用 —— 模型会按不存在的工具规划，然后调用失败。
- **工具链引用**：slash command、skills、agents 的名字和数量都是实际清点的。你的目录结构不同就得对一遍。

死引用是这类文件最常见的问题：写下时是对的，装过新工具、删过旧命令之后没人回头改，于是提示词里一整段规则静默失效。改完建议逐条核对文档提到的东西是否真的存在。

## 不在这个仓库里的

权限放行清单（Codex 的 `rules/default.rules`、Claude Code 的 settings 允许项）不适合公开 —— 那类文件会沉淀内网主机、账号、端口，甚至凭据。它们是逐次批准累积出来的，需要定期清理，但清理归清理，不要上传。
