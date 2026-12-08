# 核桃算力指南

面向 AI Agent 的 SenseCore 算力使用指南。先用 CCI 调试程序和验证挂载，再用 ACP 执行正式训练或评测。代码、输入、日志和检查点放在 AFS，长期归档可转存 AOSS。

日常操作优先使用已认证的 SCO CLI 和可信 SSH。第一次配置从 [SCO 配置与排障](walnut-compute/references/sco-cli.md) 开始。

## 最新可复用工作流

1. **确认目标与资源。** 核对账号、Region、工作空间和目标资源，分别检查用户配额、当前占用和实际可分配容量。 [CCI 与 ACP](walnut-compute/references/compute.md)
2. **用 CCI 验证最小流程。** 通过 SSH 登录，确认实例和容器就绪，在实际 AFS 挂载路径检查输入、环境和输出权限。遇到连接超时，用 SCO 查同一应用的就绪状态和当前端口。Mac 直连网络不通时，可使用已有授权的 Ubuntu 跳板。 [CCI 连接和重启](walnut-compute/references/compute.md#cci-连接和重启) · [SSH 跳板](walnut-compute/references/ssh-jump.md)
3. **冻结输入，再提交 ACP。** 记录代码、镜像、数据清单、模型、参数、挂载路径和截止时间。在目标容器的挂载视图中预检发布包。提交后记录任务 Name，检查全部 Worker、事件和实际日志。 [ACP 正式任务](walnut-compute/references/compute.md#acp-正式任务) · [长任务发布与接续](walnut-compute/references/acp-long-runs.md)
4. **独立读回产物并收尾。** 从持久化目录加载检查点或复算评测结果，核对任务覆盖、平台终态和资源占用。任务中断时按原预算补缺失范围。需要跨账号归档时，由接收账号实际列出 AOSS 对象、下载样本并核对 SHA-256。 [长任务验收](walnut-compute/references/acp-long-runs.md#验收原始结果) · [AFS 与 AOSS](walnut-compute/references/storage.md)

## 执行入口

将 [`walnut-compute/`](walnut-compute/) 整个目录放进 Agent 支持的 Skills 目录。在 Codex 中可显式调用 [`$walnut-compute`](walnut-compute/SKILL.md)。

```text
用 $walnut-compute 检查目标 CCI 的 SSH、容器就绪状态和 AFS 挂载。
用 $walnut-compute 核对指定 ACP 作业的全部 Worker，并读回日志、指标和检查点。
用 $walnut-compute 验证接收账号能从 AOSS 下载归档样本，并与源文件比对 SHA-256。
```

| 遇到的问题 | 查阅 |
| --- | --- |
| 认证、Region code 或 CLI 参数有差异 | [SCO CLI 配置与排障](walnut-compute/references/sco-cli.md) |
| MCP 返回空正文、裁切结果或不支持参数 | [SCO MCP 接入与验收](walnut-compute/references/mcp.md) |
| GPU 利用率低，想验证增加并发是否有效 | [ACP 性能诊断](walnut-compute/references/performance.md) |
| AFS 写入失败、归档中断或接收账号无法读回 | [AFS 与 AOSS](walnut-compute/references/storage.md) |

## 验收与常见问题

- `sco doctor` 用于本机诊断。认证和权限通过目标工作空间内的实际只读查询确认。
- CCI 与 ACP 可能以不同的方式挂载同一 AFS 目录。按容器内的实际路径核对文件和写权限。遇到 `ENOSPC` 时同时检查卷容量与用户目录配额。
- ACP 已创建、全部 Worker 已结束、应用结果可复算各有对应的证据。日志缺失时保留平台和 Worker 状态，并从持久化目录查找应用证据。
- 调整并发时，固定工作量和验收标准，比较已审计有效回合数、耗时和 GPU 卡时。GPU 利用率用于定位瓶颈，短对照仅报告已跑完的范围。

## 依据

- [SenseCore CCI CLI](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/CCI/instances/list) · [ACP 提交](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/ACP/instances/create) · [ACP 日志](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/ACP/instances/stream-logs)
- [AFS CLI](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/AFS/overview) · [SCO ADS 同步](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/ADS/instances/sync) · [AOSS 文档](https://www.sensecore.cn/help/docs/cloud-foundation/storage/aoss)
- [OpenSSH ProxyJump](https://man.openbsd.org/ssh_config#ProxyJump) · [sco-mcp 上游仓库](https://github.com/A1pine/sco-mcp) · [Skills 文档](https://learn.chatgpt.com/docs/build-skills)

## 操作边界

在授权的账号和工作空间内操作。提交、停止、删除或变更权限前核对实际目标。平台操作超时后先读回状态，凭据留在本机授权环境。

持续项目在 AFS 中保留项目说明和交接记录，写明版本、输入、启动方式、产物位置及接续入口。报告列明已验收的范围和仍待读回的证据。资源规格、配额和 CLI 参数以当前工作空间及安装版本为准。

## 更新日志

### 2026-12-08

- 补充 ACP 长任务发布与接续、并发与吞吐诊断、SCO 配置排障及 AFS 到 AOSS 的中断恢复。

### 2026-12-03

- 补充 Mac 直连 CCI 网络失败时的 Ubuntu 跳板配置、主机密钥校验和两段登录验收。 [SSH 跳板](walnut-compute/references/ssh-jump.md)
