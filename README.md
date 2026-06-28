# XixiCode

> 一个运行在终端里的 AI 编程助手，基于 [Textual](https://textual.textualize.io/) 构建。

XixiCode 能自主读代码、写文件、跑命令、根据报错自动调试。就像在终端里有一个能真正干活儿的 AI 同事。

## 功能

- **终端 TUI 界面** — 全功能终端聊天，支持深色主题、Tab 补全、`@文件路径` 引用
- **多协议支持** — 兼容 Anthropic、OpenAI 及第三方代理（openai-compat），多 Provider 可切换
- **文件读写** — 读取、精确编辑、创建文件，支持文件变更追踪与 `/rewind` 回滚
- **命令执行** — 执行 Shell 命令并处理输出
- **Plan 模式** — 先讨论设计方案，确认后再动手写代码
- **两层上下文压缩** — 工具结果裁剪 + LLM 摘要，支持长时间会话（`/compact`）
- **MCP 扩展** — stdio / HTTP 双传输，ToolSearch 延迟加载工具 Schema
- **子 Agent / Multi-Agent** — 后台子 Agent、Fork 模式、团队协调（Coordinator + Git Worktree 隔离）
- **记忆系统** — JSONL 会话持久化、跨会话记忆、自动记忆提取
- **权限控制** — 五种模式 + 危险命令检测 + 路径沙箱 + YAML 规则引擎
- **Hook 系统** — 生命周期钩子（command / prompt / HTTP / agent）
- **内置技能** — 代码审查、Commit 生成、测试运行等（`/review` `/commit` `/test` 等）
- **自定义指令** — 通过 `XIXICODE.md` 注入项目级系统指令

## 环境要求

- Python 3.11+
- Git（Worktree 功能需要）
- 推荐使用 [uv](https://docs.astral.sh/uv/) 管理依赖
- 使用 MCP 时建议安装 Node.js（`npx` 启动 MCP 服务器）

## 快速开始

```bash
git clone https://github.com/xixi-xjl/Xixicode.git
cd Xixicode

# 安装依赖
uv sync

# 创建配置文件（二选一）
mkdir -p .xixicode
cp config.example.yaml .xixicode/config.yaml
# 编辑 config.yaml，填入 API Key 或设置环境变量

# 设置 API Key（推荐）
export ANTHROPIC_API_KEY=sk-...

# 启动
uv run xixicode
```

也可将配置放在用户目录 `~/.xixicode/config.yaml`，适合全局使用。

## 配置

XixiCode 会**合并**以下配置文件（后者覆盖前者）：

1. `~/.xixicode/config.yaml` — 用户级默认
2. `<项目>/.xixicode/config.yaml` — 项目级
3. `<项目>/.xixicode/config.local.yaml` — 本地私有（建议不提交 Git）

完整示例见仓库根目录 [`config.example.yaml`](config.example.yaml)。

### 最小配置

```yaml
providers:
  - name: anthropic
    protocol: anthropic
    base_url: https://api.anthropic.com
    api_key: "${ANTHROPIC_API_KEY}"
    model: claude-sonnet-4-6
    thinking: false
```

### 多模型配置

```yaml
providers:
  - name: anthropic
    protocol: anthropic
    base_url: https://api.anthropic.com
    api_key: "${ANTHROPIC_API_KEY}"
    model: claude-sonnet-4-6

  - name: openai
    protocol: openai
    base_url: https://api.openai.com/v1
    api_key: "${OPENAI_API_KEY}"
    model: gpt-4o
```

配置多个 Provider 时，启动 TUI 会让你选择使用哪一个。

### 第三方代理（OpenAI 兼容协议）

```yaml
providers:
  - name: my-proxy
    protocol: openai-compat
    base_url: https://your-proxy.com/v1
    api_key: "${OPENAI_API_KEY}"
    model: claude-sonnet-4-6
```

### 完整配置项

```yaml
providers:
  - name: my-provider
    protocol: anthropic            # anthropic | openai | openai-compat
    base_url: https://api.anthropic.com
    api_key: "${ANTHROPIC_API_KEY}"
    model: claude-sonnet-4-6
    thinking: false
    context_window: 200000
    max_output_tokens: 8192

permission_mode: default             # default | acceptEdits | plan | bypassPermissions | dontAsk

enable_fork: true
enable_verification_agent: false
enable_coordinator_mode: false
teammate_mode: ""                    # "" | in-process

worktree:
  symlink_directories: [node_modules, .venv, vendor]
  stale_cleanup_interval: 3600
  stale_cutoff_hours: 24

mcp_servers:
  - name: context7
    command: npx
    args: ["-y", "@upstash/context7-mcp"]

# hooks: []                         # 可选 Hook 规则
```

`api_key` 支持 `${ENV_VAR}` 从环境变量读取。若留空，按协议自动读取 `ANTHROPIC_API_KEY` 或 `OPENAI_API_KEY`。

### 其他配置文件

| 文件 | 说明 |
|------|------|
| `XIXICODE.md` | 项目/custom 指令（项目根 / `.xixicode/` / `~/.xixicode/`） |
| `.xixicode/permissions.yaml` | 权限规则（项目 / 用户 / local 三层） |
| `.xixicode/memories.md` | 跨会话记忆存储 |

## 用法

### 交互模式

```bash
uv run xixicode
# 或安装后：xixicode
```

```
  /\_/\    XixiCode v0.2.0
 ( o.o )   claude-sonnet-4-6
  > ^ <    /home/user/projects
   ❯ 写一个判断回文字符串的函数
```

### 非交互模式（管道式单次执行）

```bash
uv run xixicode --mode bypassPermissions -p "修复 src/main.py 里的 bug"
```

### 权限模式

| 模式 | 说明 |
|------|------|
| `default` | 写文件、执行 Bash 前询问用户确认 |
| `acceptEdits` | 自动批准 Edit/Write，Bash 仍需确认 |
| `plan` | 只读模式，拒绝所有写操作 |
| `bypassPermissions` | 跳过所有确认，AI 自主执行 |
| `dontAsk` | 禁止的操作直接拒绝，不询问 |

命令行可临时覆盖：`xixicode --mode plan`

### 斜杠命令

| 命令 | 说明 |
|------|------|
| `/help` | 显示帮助 |
| `/clear` | 清空对话 |
| `/compact` | 压缩上下文 |
| `/plan` | 切换 Plan 模式 |
| `/session list` / `resume` / `new` | 会话管理 |
| `/memory` | 管理长期记忆 |
| `/permission` | 管理权限规则 |
| `/mcp` | MCP 服务器状态 |
| `/status` | 当前会话信息 |
| `/worktree` | Git Worktree 管理 |
| `/tasks` | 后台子 Agent 任务 |
| `/trace` | Agent 父子追踪树 |
| `/rewind` | 回滚文件变更 |
| `/skill <name>` | 调用技能 |
| `/review` `/commit` `/test` | 内置技能（动态注册） |

## 项目结构

```
.
├── config.example.yaml   # 配置模板（提交到 Git）
├── pyproject.toml
├── tests/                # 548 个测试用例
└── xixicode/
    ├── __main__.py       # CLI 入口
    ├── app.py            # Textual TUI
    ├── agent.py          # Agent 主循环
    ├── client.py         # LLM 客户端
    ├── config.py         # 配置加载
    ├── styles.tcss       # TUI 样式
    ├── tools/            # 内置工具（Read/Write/Edit/Bash/Grep/Glob/Agent…）
    ├── commands/         # 斜杠命令
    ├── agents/           # 子 Agent（Fork、任务调度、追踪树）
    ├── memory/           # 会话持久化、记忆、XIXICODE.md 指令
    ├── permissions/      # 权限检查、沙箱、规则引擎
    ├── hooks/            # Hook 系统
    ├── mcp/              # MCP 客户端
    ├── skills/           # 技能包
    ├── teams/            # Multi-Agent 团队协作
    ├── worktree/         # Git Worktree
    ├── context/          # 上下文压缩与 Token 预算
    └── filehistory/      # 文件变更追踪
```

## 开发

```bash
uv sync
uv run pytest tests/      # 544 passed
uv run xixicode
uv build                  # 构建 wheel
```

## License

[MIT](LICENSE)
