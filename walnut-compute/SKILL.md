---
name: walnut-compute
description: Operate authorized SenseCore compute and storage from an agent using SCO CLI, optional SCO MCP, and trusted SSH. Use for CCI access or debugging, ACP job submission or verification, AFS mounts and quotas, and AFS-to-AOSS archives. 用于 SenseCore 的 CCI、ACP、AFS 和 AOSS 运维验收。
---

# walnut算力skill

优先使用已认证的 SCO CLI 和可信 SSH。SCO MCP 可以替代当前环境中已与 CLI 对照验收的步骤。保留用户指定的工作空间、资源、工具和截止条件。

## 确认目标

- 先读项目交接记录和已有本机上下文，确认账号、SCO profile、Region、可用区、工作空间及精确资源 Name。遇到多个账号时分别使用各自的隔离配置，核对所有者和资源身份。
- 先做与任务相关的实际只读调用。安装、认证和帮助输出用于定位环境。优先复用可用的本机登录，缺少认证时通过官方 CLI 完成。密钥、带签名链接、连接配置和原始环境变量留在授权环境。
- 使用本次授权范围内的资源。提交、启动、停止、删除、覆盖文件、加权限和修改配额前，核对目标与授权。平台操作超时后先读回，确认服务端对象、状态及占用，再决定是否重试。

## 选择流程

| 任务 | 阅读 |
| --- | --- |
| CCI SSH 恢复、CPU/GPU 调试、ACP 提交、Worker 和训练产物验收 | [CCI 与 ACP](references/compute.md) |
| Mac 直连 CCI 遇到网络故障，配置或使用已有 Ubuntu 跳板 | [SSH 跳板回退](references/ssh-jump.md) |
| AFS 挂载、目录权限与容量、ADS 迁移、AOSS 接收账号读回 | [AFS 与 AOSS](references/storage.md) |
| 长任务的发布包预检、失败接续、原始结果验收 | [ACP 长任务与接续](references/acp-long-runs.md) |
| 推理与仿真评测的 GPU 利用率、并发与吞吐 | [性能诊断](references/performance.md) |
| SCO 本机认证、配置和参数差异 | [SCO CLI](references/sco-cli.md) |
| 已安装 SCO MCP、工具兼容性检查或调用异常 | [SCO MCP](references/mcp.md) |

先在 CCI 验证环境、路径和最小运行，再由 ACP 执行正式训练或批量任务。仅搬运数据或读取产物时优先检查是否有足够的零 GPU 资源。实际可分配容量、用户配额、当前占用分别核对。

## 回报实际结果

记录验收时间、验证过的账号与资源范围、平台状态、容器或 Worker 状态、产物读回和收尾。按任务需要区分已验收、未执行和失败项。使用脱敏的证据摘要。长期任务把代码、输入清单、日志、检查点和验收证据保存在约定的持久化目录，并在项目交接文档中记录启动方法、已完成范围、已知问题和恢复入口。
