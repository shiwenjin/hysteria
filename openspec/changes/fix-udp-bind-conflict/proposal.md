# Change: 修复服务端 UDP 端口绑定冲突和 DNS 解析问题

## Why
服务端在处理大量 UDP 会话时，出现频繁的 "listen udp :0: bind: address already in use" 错误。该错误发生在为每个 UDP 会话创建新的 UDP 连接时，系统尝试自动分配端口（端口 0）但发生冲突。这会导致：
- UDP 会话创建失败
- 客户端连接不稳定
- 服务端日志中出现大量警告信息

**根本原因分析**：
1. **TUN 接口模式导致大量 UDP 会话**：当客户端使用 TUN 接口时，所有通过 TUN 接口的网络流量都会被代理。每个不同的 UDP 目标地址都会创建一个新的 UDP 会话，包括：
   - DNS 查询（每个不同的 DNS 服务器）
   - 系统服务发现（mDNS、SSDP 等）
   - 应用程序的网络请求
   - 本地网络广播和多播流量
2. **端口绑定冲突**：当多个 UDP 会话并发创建连接时，都使用 `net.ListenUDP("udp", nil)` 绑定到端口 0（系统自动分配），在高并发场景下可能出现端口分配冲突。
3. **缺乏配置优化**：当前配置没有排除本地网络和系统服务流量，导致大量不必要的 UDP 会话被创建。
4. **DNS 配置错误**：服务端配置中使用了无效的 DNS 服务器地址（如测试占位符 `4.6.8.0:53`），导致 DNS 解析超时和 TCP 连接失败。

## What Changes
- **MODIFIED**: 改进服务端 UDP 连接创建的错误处理机制
  - 当 UDP 绑定失败时，实现重试机制（使用指数退避）
  - 增加更详细的错误日志，帮助诊断配置问题
  - 优化并发场景下的端口分配策略

- **ADDED**: 配置验证和诊断功能
  - 在服务启动时验证 outbound 配置
  - 验证 DNS 解析器配置，检测无效的 DNS 服务器地址
  - 提供配置建议，帮助用户正确配置 UDP 绑定地址和 DNS 服务器
  - 在配置文件中添加相关配置选项的文档说明
  - 检测 TUN 接口配置，建议添加路由排除规则以减少不必要的 UDP 会话

- **ADDED**: 改进的错误处理和日志
  - 区分不同类型的 UDP 错误（配置错误 vs 临时错误）
  - 改进 DNS 解析错误的处理和日志，提供更清晰的错误信息
  - 提供更清晰的错误信息，指导用户检查配置文件（包括 DNS 配置）
  - 在错误日志中包含配置相关的上下文信息（DNS 服务器地址、超时设置等）

## Impact
- **Affected specs**: `server-udp` (新建)
- **Affected code**: 
  - `core/server/udp.go` - UDP 会话管理
  - `core/server/config.go` - 默认 outbound 实现
  - `app/cmd/server.go` - 服务端配置和错误日志
  - `app/cmd/client.go` - 客户端配置（TUN 路由排除建议）
  - `extras/outbounds/ob_direct.go` - Direct outbound UDP 实现
  - `extras/outbounds/dns_standard.go` - DNS 解析器实现
- **Breaking changes**: 无
- **Migration**: 无需迁移，向后兼容

