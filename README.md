# walnut算力skill

面向 SenseCore 算力环境的 Agent Skill。它让 Agent 用已认证的命令行完成资源预检、任务操作和结果验收。

## 这个 Skill 能做什么

- **检查算力资源。** 核对当前账号、区域和工作空间，查询 CCI、ACP 和计算规格，分别检查个人额度、当前占用和可分配容量。
- **恢复 CCI 连接。** 排查 SSH 超时、公钥认证和主机指纹问题。在授权范围内启动已暂停的目标，逐步验证容器就绪、SSH 登录和 AFS 文件读回。Mac 直连网络失败时，可按条件切换到已授权的 Ubuntu 跳板。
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

## 参考文档

| 主题 | 仓库指南 | 对应资料 |
| --- | --- | --- |
| CCI 与 ACP | [算力操作](walnut-compute/references/compute.md)覆盖 CCI 登录与恢复、ACP 提交、Worker 状态和产物验收。 | [CCI CLI](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/CCI/instances/list) · [ACP 提交](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/ACP/instances/create) · [ACP 日志](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/ACP/instances/stream-logs) |
| SSH 跳板 | [跳板配置与回退](walnut-compute/references/ssh-jump.md)覆盖 Mac 直连失败判定、Ubuntu 跳板配置和两段登录验收。 | [OpenSSH ProxyJump](https://man.openbsd.org/ssh_config#ProxyJump) |
| AFS 与 AOSS | [存储与归档](walnut-compute/references/storage.md)覆盖挂载、目录配额、归档、接收方读回和 SHA-256 核验。 | [AFS CLI](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/AFS/overview) · [SCO ADS 同步](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/ADS/instances/sync) · [AOSS 文档](https://www.sensecore.cn/help/docs/cloud-foundation/storage/aoss) |
| ACP 长任务 | [发布与接续](walnut-compute/references/acp-long-runs.md)覆盖冻结输入、恢复缺失范围、预算和原始结果验收。 | |
| 性能诊断 | [吞吐与并发](walnut-compute/references/performance.md)覆盖可比的 GPU、CPU、I/O 采样和有界对照。 | |
| SCO CLI | [配置与排障](walnut-compute/references/sco-cli.md)覆盖本机认证、Region 和参数差异。 | |
| SCO MCP | [接入与兼容性](walnut-compute/references/mcp.md)覆盖只读会话、与 CLI 的对照验收、参数差异和回退。 | [sco-mcp 上游仓库](https://github.com/A1pine/sco-mcp) |

## 更新日志

### 2026-12-08

- 补充 ACP 长任务发布与接续、并发与吞吐诊断、SCO 配置排障及 AFS 到 AOSS 的中断恢复。

### 2026-12-03

- 新增 Mac 访问 CCI 的跳板回退。直连遇到网络故障时，先核对 CCI 就绪状态和端口映射，再通过私有网络上的 Ubuntu 使用 OpenSSH `ProxyJump`。
- 补充可复用的 SSH 配置、可信主机密钥校验和两段登录验收步骤。 [跳板配置与回退](walnut-compute/references/ssh-jump.md)
