# walnut算力skill

面向 SenseCore 算力环境的 Agent Skill。通过已认证的 SCO CLI 管理 CCI 和 ACP，核对 AFS 挂载与 AOSS 归档，并让 Agent 分别验收资源状态、任务运行和实际产物。

## 使用

将本仓库的 [`walnut-compute/`](walnut-compute/) 整个目录放进你的 Agent 支持的 Skills 目录。在 Codex 中可显式调用 [`$walnut-compute`](walnut-compute/SKILL.md)。

```text
用 $walnut-compute 检查目标 CCI 的连接和 AFS 挂载，回报 SSH、容器就绪和文件读回的各自结果。
```

使用时需要目标环境的授权与本机配置。SCO MCP 是可选入口。Skills 的发现与安装方式见 [官方 Skills 文档](https://learn.chatgpt.com/docs/build-skills)。

[Skill 入口](walnut-compute/SKILL.md) · [CCI 和 ACP](walnut-compute/references/compute.md) · [AFS 和 AOSS](walnut-compute/references/storage.md) · [SCO MCP](walnut-compute/references/mcp.md)
