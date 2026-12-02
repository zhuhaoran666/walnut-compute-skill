# walnut算力skill

面向 SenseCore 算力环境的 Agent Skill。它让 Agent 用已认证的命令行完成资源预检、任务操作和结果验收。

## 这个 Skill 能做什么

- **检查算力资源。** 核对当前账号、区域和工作空间，查询 CCI、ACP 和计算规格，分别检查个人额度、当前占用和可分配容量。
- **恢复 CCI 连接。** 排查 SSH 超时、公钥认证和主机指纹问题。在授权范围内启动已暂停的目标，逐步验证容器就绪、SSH 登录和 AFS 文件读回。
- **提交和验收 ACP 任务。** 核对镜像、规格、挂载和运行预算，提交后跟踪各个 Worker，读取日志、指标和检查点，并复查临时资源是否释放。
- **归档和验证文件。** 核对 AFS 挂载路径和目录配额。通过 SCO ADS 或 S3 兼容客户端归档到 AOSS，并用接收账号实际列出对象、下载样本和核对 SHA-256。
- **选用合适的 SCO MCP 工具。** 用同一已知资源对照 MCP 和官方 CLI，确认当前版本能执行哪些操作。遇到参数差异、输出裁切或接口缺口时，使用已验证的命令行入口。

Agent 会分别回报资源状态、实际读回的结果和仍待验证的环节。

## 使用

将本仓库的 [`walnut-compute/`](walnut-compute/) 整个目录放进你的 Agent 支持的 Skills 目录。在 Codex 中可显式调用 [`$walnut-compute`](walnut-compute/SKILL.md)。

```text
用 $walnut-compute 检查目标 CCI 的连接和 AFS 挂载，回报 SSH、容器就绪和文件读回的各自结果。
用 $walnut-compute 核对指定 ACP 任务的全部 Worker，并确认日志、指标和检查点是否可读。
用 $walnut-compute 验证接收账号能从 AOSS 列出归档对象、下载样本并对照源文件的 SHA-256。
```

使用时需要目标环境的授权与本机配置。SCO MCP 是可选入口。Skills 的发现与安装方式见 [官方 Skills 文档](https://learn.chatgpt.com/docs/build-skills)。

[Skill 入口](walnut-compute/SKILL.md) · [CCI 和 ACP](walnut-compute/references/compute.md) · [AFS 和 AOSS](walnut-compute/references/storage.md) · [SCO MCP](walnut-compute/references/mcp.md)
