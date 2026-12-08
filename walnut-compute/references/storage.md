# AFS 与 AOSS

## 验证来源和挂载

- 用各自的 SCO profile 核对迁出身份与接收身份，明确目标 Region、可用区、源 AFS 卷和目录。在已授权的 CCI 或 ACP 容器中检查实际挂载与文件范围。
- CCI 整卷挂载与 ACP 个人子目录挂载可能改变路径。用实际挂载信息、小文件读取和授权写入来验证路径。目录配额表可能取整，精确容量用环境支持的字节级查询。卷剩余空间与用户目录配额分别核对。
- 传输前冻结源目录或保留可复查的快照。记录相对路径、文件类型、字节数和校验和，决定如何保留符号链接和空目录。校验和缺失时按实际证据注明验收范围。变动源需要增量复核。

## 选择传输方式

1. 在目标区域检查官方 SCO ADS 是否支持所需的源和 AOSS 目标。支持时用 ADS。从已挂载的 AFS 读取，目标明确为私有桶的独立前缀。
2. ADS 接口或归档语义有缺口时，使用该环境已认证的 S3 兼容客户端。开启上传前核对源与目标方向、覆盖条件及剩余容量。只有在明确要求镜像删除时才考虑带删除语义的命令。退出 0 但传输报告显示部分成功时，继续核对清单，只补已确认缺失的对象。
3. 对照源清单、传输结果和目标对象清单。符号链接和空目录可用清单或保留这些语义的归档格式，按实际恢复方式测试。对象键、大小、内容哈希分别核对。分片 ETag 和内容 SHA-256 分别记载。

## 中断后的传输接续

- 为每次迁移保存独立清单和持久化状态，分别记录下载、上传、对象读回校验和本地清理。逐对象提交完成回执后再清理已确认归属的暂存文件。遇到未知文件、符号链接或临时文件格式变化时，先保留现场并核对客户端版本和任务归属。
- 续跑时对照原清单、已校验回执和目标对象，优先补未完成项。使用分片上传时记录归属于本任务的上传会话，按客户端支持的方式恢复或取消。单独核对已验证字节数、对象数和传输错误。
- 需要长期搬运时，核对平台运行时限、工作空间配额、源站访问及目标桶认证。仅需要搬运或读回时优先检查零 GPU 资源。从目标容器分别验证源文件可读和目标已认证读写。网络握手只证明传输路径可达。

## 接收账号读回

先以接收账号验证现有权限、身份与网络。确需调整权限且已获授权时，只授予指定范围的列举和读取权限。下例使用已经配置好的 S3 兼容客户端 profile，目标文件是本地临时目录中的样本副本。

```sh
aws --profile "$AOSS_RECIPIENT_PROFILE" --endpoint-url "$AOSS_ENDPOINT" \
  s3api list-objects-v2 --bucket "$AOSS_BUCKET" --prefix "$AOSS_ARCHIVE_PREFIX"

aws --profile "$AOSS_RECIPIENT_PROFILE" --endpoint-url "$AOSS_ENDPOINT" \
  s3api get-object --bucket "$AOSS_BUCKET" --key "$AOSS_SAMPLE_KEY" "$LOCAL_SAMPLE_PATH"

openssl dgst -sha256 "$LOCAL_SAMPLE_PATH"
```

对照源清单中的哈希。多卷归档分别验证，按用户要求说明是抽样读回还是全量校验。只查找已归档文件时，从已验收的桶前缀查询。迁移验收完成后清理本次授权的临时文件和资源，源目录删除需独立授权。

[官方 AFS CLI](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/AFS/overview) · [官方 ADS 同步](https://www.sensecore.cn/help/docs/CLI/SCO_Refrence/ADS/instances/sync) · [官方 AOSS 文档](https://www.sensecore.cn/help/docs/cloud-foundation/storage/aoss)
