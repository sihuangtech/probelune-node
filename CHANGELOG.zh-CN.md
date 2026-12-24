# 更新日志

[English](CHANGELOG.md)

按版本记录主要改动。日期为发布日期（UTC+8）。下载文件和验证说明见 [GitHub Releases](https://github.com/sihuangtech/probelune-node/releases)。

## [0.1.2] - 2026-12-25

### 变更

- 容器编译环境升级到 Go 1.27.5（原为 1.27.3）。
- 容器运行环境升级到 Alpine 3.25.1（原为 3.24.3）。
- 更新 Go 模块，包括 `github.com/miekg/dns` 1.1.74 和 `golang.org/x/net` 0.65.0。

## [0.1.1] - 2026-11-03

v0.1.1 的源码快照于 2026-11-04 更新过。

### 新增

- UDP 检测，支持限定长度的文本或十六进制请求和响应内容断言。收到非空响应才算成功；超时不能证明端口已关闭。

### 变更

- TCP 和 UDP 共用经过策略检查的地址解析、固定连接、截止时间和取消处理。
- 任务分发和能力声明使用同一个执行器注册表。
- 协议依赖更新到 `v0.1.1`。

### 修复

- 重连期间临时文件被重命名时，离线结果队列排序会崩溃的问题。

## [0.1.0] - 2026-11-03

### 新增

- 只需出站连接的注册、心跳和有时限的任务租约。
- HTTP/HTTPS、TCP、ICMP 和 DNS 检测；安装相应工具后可执行有限制的 MTR 和路由追踪诊断。
- CIDR 访问策略、固定 DNS 地址连接、明确的 TLS 行为和经过校验的进程参数。
- 结果去重、离线持久缓冲、任务取消和凭据吊销。
- 容器和 systemd 部署方式，以及中英文文档。

### 修复

- 响应未使用 TLS 时，证书有效期断言现在会判为失败。

[0.1.2]: https://github.com/sihuangtech/probelune-node/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/sihuangtech/probelune-node/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/sihuangtech/probelune-node/releases/tag/v0.1.0
