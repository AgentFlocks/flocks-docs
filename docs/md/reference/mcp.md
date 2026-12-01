# MCP 参考（1 个对外工具）

版本基线：2026-12-01，核心源码提交 `fa86a42292830d77277712ea30f7ecbd6d710c2d`。具体部署版本及扩展能力以实例为准。

[API · 59 项](/md/reference/api) · [MCP · 1 个对外工具](/md/reference/mcp) · [CLI · 73 个末级命令](/md/reference/cli)

对外 `flocks mcp serve` 当前仅注册 `flocks_exec`，已通过服务对象 `list_tools` 核验。它是 Agent 执行入口，不等于对 59 个 HTTP API 的完整工具映射；连接外部 MCP 后可用的第三方工具不计入这个对外工具数。

## 1 两种角色

| 角色/入口 | 用途 | 协议 |
| --- | --- | --- |
| Flocks 作为 MCP 客户端 | 连接外部工具服务，将其工具与资源接入 Flocks | 本地 stdio；远程 SSE / Streamable HTTP，按配置选择或自动探测 |
| Flocks 对外 MCP 服务 | 让其他 MCP 客户端执行 Flocks Agent 回合 | flocks mcp serve；stdio；不监听 HTTP 端口 |

## 2 连接外部 MCP 服务

```bash
flocks mcp list --format json
flocks mcp add --name remote-demo --type remote --url https://example.com/mcp --no-oauth
flocks mcp add --name local-demo --type local --command 'python -m my_mcp_server'
flocks mcp connect local-demo
flocks mcp tools local-demo
flocks mcp refresh local-demo
flocks mcp disconnect local-demo
```

CLI 的 `--command` 使用 `shlex.split()` 解析，支持 shell 风格引号；它并不调用 shell，也不等价于 Windows CMD 的完整解析规则。复杂 Windows 路径或参数建议使用 JSON command 数组。配置写入用户级配置；`--global` 保留兼容但隐藏，不切换配置作用域。显式传 `--oauth` 或 `--no-oauth` 时不会弹出 OAuth 询问；省略时会询问。

远程连接配置支持认证头与 Secret 引用。Secrets 必须事先在当前运行环境配置；示例中的引用不是现成凭据。具体传输、字段和认证形式由配置与服务端共同决定。

| 配置字段 | 适用类型 | 类型与约束 | 说明 |
| --- | --- | --- | --- |
| type | 全部 | local / remote / sse；必填 | 配置中的 sse 为兼容远程类型 |
| command | local | string[]；必填 | 可执行文件与各参数组成的数组 |
| environment | local | object 或 null | 进程环境变量；也接受 env 输入别名 |
| url | remote / sse | string；必填 | 外部 MCP 地址 |
| transport | remote / sse | auto / sse / http；默认 auto | http 表示 Streamable HTTP |
| headers | remote / sse | object 或 null | 额外 HTTP 请求头 |
| oauth | remote / sse | object / false / null | 对象含 clientId、clientSecret、scope；不代表完整登录已实现 |
| enabled | 全部 | boolean 或 null | 启用状态；null 时由运行时默认逻辑处理 |
| timeout | 全部 | integer > 0 或 null | 配置超时值；不要与所有内部超时强行等同 |
| group | 全部 | string 或 null | 服务分组 |

配置模型依据：McpLocalConfig 与 McpRemoteConfig。这些模型允许额外字段；运行时可能读取兼容字段，额外字段不能自动解释为已支持的固定契约。

## 3 对外提供 MCP 服务

当前通过 `flocks mcp serve` 对外提供 **1 个 MCP 工具**。客户端可通过 MCP `tools/list` 获取以下清单；Flocks 内部工具以及接入的第三方 MCP 工具不会在这个入口逐个对外导出。

| 工具名称 | 功能 | 输入参数 | 输出与错误 |
| --- | --- | --- | --- |
| `flocks_exec` | 执行一轮 Flocks Agent 任务；可续接已有会话 | `prompt`：必填非空字符串；`session_id`：可选，会话 ID；`model`：可选，`provider/model` | 成功返回执行结果对象，包含会话 ID、最终文本及用量；执行失败返回 MCP 工具错误。完整契约见 4 节 |

此能力适用于允许本地运行时的安装。managed 托管安装会拒绝启动并退出 2；它不能通过 MCP 参数绕开受管服务策略。MCP 客户端需能找到 flocks 可执行文件，工作目录必须存在，模型供应商与凭据在服务环境中配置。

```json
{
  "mcpServers": {
    "flocks": {
      "command": "flocks",
      "args": [
        "mcp",
        "serve",
        "-C",
        "/path/to/project",
        "--permission-mode",
        "plan",
        "--allowed-tools",
        "read,glob,grep",
        "--max-budget",
        "1"
      ]
    }
  }
}
```

客户端配置外层结构以所用客户端为准。stdout 是 MCP 协议流，诊断写 stderr；服务等待 stdin 输入是正常行为，不提供浏览器页面或远程 HTTP 地址。

## 4 flocks\_exec 工具契约

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| prompt | string | 是 | 非空提示词；空白输入会报错 |
| session\_id | string 或 null | 否 | 续接已有会话；省略通常创建新会话 |
| model | string 或 null | 否 | provider/model；省略使用运行环境中的模型选择规则 |

```json
{
  "name": "flocks_exec",
  "arguments": {
    "prompt": "请读取 README 并概括项目结构",
    "model": "provider/model"
  }
}
```

成功时返回共享执行引擎的结果对象，由 MCP SDK 包装为工具结果；不要把以下对象误认为 JSON-RPC 外层报文。

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| type | string | 固定 result |
| session\_id | string 或 null | 执行使用的会话 ID |
| success | boolean | 成功为 true |
| result | string | 最终文本 |
| error | string 或 null | 错误说明；本工具对失败结果抛出异常 |
| usage.input\_tokens | integer | 累计输入 Token |
| usage.output\_tokens | integer | 累计输出 Token |
| usage.requests | integer | 模型请求计数 |
| usage.cost\_by\_currency | object | 按币种汇总的费用 |

失败的引擎结果会转换为 MCP 工具错误，因此不能要求失败也总是返回 success:false 的同形业务对象。目录、权限、允许/禁止工具、沙箱与预算均在服务启动时固定；客户端不能在工具 arguments 中覆盖这些限制。单个服务串行执行，预算每次工具调用重新计算。此 MCP 工具不提供 image、json-schema、config、agent 等 CLI 全量选项。

实现：MCP 服务、启动参数与托管限制。

## 5 OAuth 与可用性边界

当前 `flocks mcp auth` 尚未实现完整 OAuth 登录流程，只打印提示。配置中存在 OAuth 字段，或 CLI 接受 `--oauth`，均不代表端到端认证流程已完成。`logout` 等 CLI 管理操作参阅 [CLI 完整参考](/md/reference/cli) 的参数说明。连接与刷新可能因凭据缺失、远程不可达、依赖未安装或服务超时失败，客户端应检查实际状态和 error 字段。
