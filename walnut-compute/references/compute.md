# CCI 与 ACP

首次配置或遇到版本差异时，参照 [SCO CLI 配置与排障](sco-cli.md)。

## 从本机确认调用范围

下面的变量由调用方从已核实的项目上下文填入。先核对当前 Region 的命令帮助，再查询一个已知资源。需要初始化时使用官方 `sco init`，并按本机版本选择交互方式。切换账号时核对配置目录和 profile，避免沿用全局活动配置。

```sh
sco_target() {
  "${SCO_BIN:-sco}" --profile "$SCO_TARGET_PROFILE" --region "$SCO_REGION_CODE" "$@"
}

sco_target version
sco_target cci apps list --workspace-name "$SCO_WORKSPACE_NAME" --page-size 20
sco_target acp jobs list --workspace-name "$SCO_WORKSPACE_NAME" --page-size 20
```

列表可能分页。用目标 Name 查详情，并核对所有者、工作空间、资源规格和页面状态。保留命令/API 的错误摘要，特别是退出 0 时附带的业务错误或空正文。配置诊断在本机终端查看即可。

## CCI 连接和重启

1. 用已验证的 SSH 别名和严格主机身份校验连接。超时或拒绝时通过 SCO 查询同一应用。区分网络、主机指纹和公钥认证问题。应用就绪但返回 `Permission denied (publickey)` 时，在本机检查实际 SSH 用户和所选密钥，用已授权的既有身份重试。
2. 目标已暂停且获准启动时发一次 start。启动、更新或排队中的应用用只读查询跟进。按应用、实例、容器分别确认就绪。调度卡住时查看实际事件，区分规格额度与集群容量。
3. 核对新实例的可信目标地址、端口映射和主机指纹，然后重试 SSH。在容器中核对预期挂载和环境。只读取文件时核对文件即可，需要验收写入时在获准目录写读小型探针并清理。已有合适且获授权的 AFS 挂载也可用于只读恢复。

```sh
sco_target cci apps describe "$CCI_APP_NAME" --workspace-name "$SCO_WORKSPACE_NAME" -o json
# 仅在同一个目标已暂停且获准启动时运行
sco_target cci apps start "$CCI_APP_NAME" --workspace-name "$SCO_WORKSPACE_NAME"
ssh -o BatchMode=yes -o StrictHostKeyChecking=yes \
  -o RemoteCommand=none -o RequestTTY=no "$CCI_SSH_ALIAS" true
```

主机键变化时从可信入口核实新指纹。使用官方平台或已知配置查端口映射。端口更新后查实际 Service 的端口及映射，再验收连接。缺少业务参数或需要特殊模板时，保留审核过的 YAML。

Mac 直连遇到 TCP 连接故障，且同一 CCI 已就绪、当前端口映射已核对时，按 [SSH 跳板回退](ssh-jump.md) 验证 Ubuntu 首跳，再通过跳板连接该 CCI。

## ACP 正式任务

需要冻结整套发布包、接续失败任务或审核原始产物时，参照 [ACP 长任务发布与接续](acp-long-runs.md)。

1. 固定代码版本、数据清单、镜像、参数、输出目录和唯一任务标签。提前在 CCI 验证数据与入口，把 GPU 用于实际计算。对照集群规格列表、个人额度、当前占用及可分配容量。
2. 检查 ACP 的 AFS 子目录挂载视图并写读探针。整卷挂载与子目录挂载可能让同一文件在 CCI 和 ACP 中有不同绝对路径。
3. 确认命令、预算和停止条件后提交一次。追踪服务端生成的精确任务 Name。复制可能提交一个新任务。进程退出、作业重启及重新提交各有独立状态，恢复操作沿用原预算和已有证据。
4. 逐一查看全部 Worker 和实际输出。有限日志快照适合定位问题。精确容器的参数拼写以所用 SCO 版本的帮助和真实读回为准。实时跟随和 TTY 按官方 CLI 使用。
5. 确认任务与 Worker 终态，读回指标和检查点。需要复现时从独立进程或容器加载原始产物并复算。日志正文、模型重载和科学比较分别记录。完成后核对没有遗留需要停止的临时资源。

示例使用已核实的计算规格、预留型配额和显式零重试。将所有变量设为当前任务实际授权的值，并按目标版本核查参数。示例命令会创建任务。

```sh
sco_target acp jobs create \
  --workspace-name "$SCO_WORKSPACE_NAME" --aec2-name "$SCO_CLUSTER_NAME" \
  --job-name "$ACP_RUN_LABEL" --container-image-url "$ACP_IMAGE_URI" \
  --training-framework pytorch --worker-nodes 1 --worker-spec "$ACP_WORKER_SPEC" \
  --quota-type reserved --retry-times 0 \
  --storage-mount "$AFS_VOLUME_ID/$AFS_SUBDIR:$ACP_MOUNT_PATH" \
  --command "$ACP_START_COMMAND"

sco_target acp jobs describe --workspace-name "$SCO_WORKSPACE_NAME" -o json "$ACP_JOB_NAME"
sco_target acp jobs get-workers --workspace-name "$SCO_WORKSPACE_NAME" "$ACP_JOB_NAME"
sco_target acp jobs stream-logs --workspace-name "$SCO_WORKSPACE_NAME" \
  "$ACP_JOB_NAME" --worker-name "$ACP_WORKER_NAME"
```

`ACP_START_COMMAND` 使用已审核的容器内入口，避免把环境密钥或签名 URL 写入启动命令。若设定终止时间，使用固定截止点，排队和接续纳入预算。达到停止条件后只处理同一目标并重新核对资源状态。

[官方 CCI CLI](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/CCI/instances/list) · [官方 ACP 提交](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/ACP/instances/create) · [官方 ACP 日志](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/ACP/instances/stream-logs)
