# Mac 经 Ubuntu 跳板访问 CCI

## 何时切换

1. Mac 优先使用已有且经过校验的 CCI 别名直连。出现连接超时、无路由或连接拒绝时，通过已认证的 SCO 查询同一应用，核对账号、工作空间、实例及容器就绪状态。按当前实例身份核对 SSH 公网地址、DNAT 端口和登录用户。
2. 目标已就绪且映射匹配，Mac 仍无法建立 TCP 连接时，经同一私有网络中的已授权 Ubuntu 跳板转发到同一 SSH 端点。若 CCI 只有 VPC 私网入口，先确认跳板具备到该入口的授权路由。
3. 主机密钥告警或 `Permission denied` 需分别核对报错一端的可信主机密钥、登录用户和授权。应用暂停时按 [CCI 恢复流程](compute.md#cci-连接和重启)处理。远程命令断线后先查询实际执行状态，再决定是否重试。

## 配置 Ubuntu 和 Mac

- **Ubuntu。** 优先复用已授权的系统 OpenSSH 和 Tailscale 等私有网络。确认 Mac 能访问跳板的 SSH 端口，Ubuntu 能访问已核对的目标地址及端口。检查跳板用户的 `AllowTcpForwarding` 和 `DisableForwarding`，以及 `PermitOpen` 是否允许配置中的目标地址和端口。用公钥登录时，也核对该公钥的转发限制。若确需新增权限，只对已授权的用户及目标调整，使用 `sshd -t` 验证服务配置后再应用。 [OpenSSH 服务端选项](https://man.openbsd.org/sshd_config#AllowTcpForwarding)
- **Mac。** 如已有经核实的配置包，先核对跳板指纹，再从授权位置取得其中的 SSH 配置与主机公钥记录。检查目标端口、`IdentityFile` 和 `UserKnownHostsFile` 是否适用。否则按下例建立独立配置。登录私钥留在 Mac，保持主机密钥严格校验，并关闭 SSH agent 转发。

将下列配置保存为 Mac 的 `~/.ssh/walnut-cci.conf`，填入已核实的值。Ubuntu 使用非默认端口时一并调整。两条路径共用目标地址、端口、用户和主机密钥。

```sshconfig
Host walnut-ubuntu
    HostName JUMP_PRIVATE_DNS_OR_IP
    Port 22
    User JUMP_SSH_USER
    IdentityFile ~/.ssh/JUMP_PRIVATE_KEY
    HostKeyAlias walnut-ubuntu-key

Host walnut-cci-direct walnut-cci-via-ubuntu
    HostName CCI_SSH_DNS_OR_IP
    Port CCI_SSH_PORT
    User CCI_SSH_USER
    IdentityFile ~/.ssh/CCI_PRIVATE_KEY
    HostKeyAlias walnut-cci-key
    PreferredAuthentications publickey

Host walnut-cci-direct
    ProxyJump none

Host walnut-cci-via-ubuntu
    ProxyJump walnut-ubuntu

Host walnut-ubuntu walnut-cci-direct walnut-cci-via-ubuntu
    IdentitiesOnly yes
    StrictHostKeyChecking yes
    UserKnownHostsFile ~/.ssh/walnut-cci.known_hosts
    GlobalKnownHostsFile none
    ForwardAgent no
    ConnectTimeout 10
```

按下例将跳板和 CCI 的**可信主机公钥**分别写入 Mac 的 `~/.ssh/walnut-cci.known_hosts`。从设备所有者的可信记录或已认证的服务端控制台取得公钥，核对类型和公钥正文，使用 `ssh-keygen -lf ~/.ssh/walnut-cci.known_hosts` 校验指纹。 [OpenSSH 客户端选项](https://man.openbsd.org/ssh_config#ProxyJump)

```text
walnut-ubuntu-key JUMP_HOST_KEY_TYPE JUMP_HOST_PUBLIC_KEY
walnut-cci-key CCI_HOST_KEY_TYPE CCI_HOST_PUBLIC_KEY
```

## 从 Mac 验收

先直连并核对返回的 CCI 主机名：

```sh
ssh -F "$HOME/.ssh/walnut-cci.conf" walnut-cci-direct hostname
```

符合回退条件时，先验证跳板登录，再验收经跳板访问 CCI：

```sh
ssh -F "$HOME/.ssh/walnut-cci.conf" walnut-ubuntu hostname &&
  ssh -F "$HOME/.ssh/walnut-cci.conf" walnut-cci-via-ubuntu hostname
```

两条命令应分别返回预期的 Ubuntu 和 CCI 主机名。使用已有配置时替换文件路径和别名。去掉 `hostname` 可打开交互终端。分别记录 Mac 到 Ubuntu 的认证、经跳板到 CCI 的实际登录，以及任务需要的 AFS 读回结果。`ssh -G` 只检查配置解析。
