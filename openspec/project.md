# Project Context

## Purpose
Hysteria 是一个基于 QUIC 协议的高性能、抗审查的代理工具。项目的主要目标包括：

- 提供快速、可靠的 TCP 和 UDP 代理服务
- 通过 HTTP/3 伪装实现抗审查能力
- 支持多种代理模式：SOCKS5、HTTP 代理、TCP/UDP 转发、Linux TProxy、TUN 等
- 提供灵活的认证、流量统计和访问控制功能
- 跨平台支持，可在所有主要平台和架构上运行

## Tech Stack
- **Go 1.23+** (使用 go1.25.1 toolchain) - 主要编程语言
- **QUIC 协议** - 基于 RFC 9000 的自定义实现，使用 Unreliable Datagram Extension (RFC 9221)
- **HTTP/3** - 用于协议伪装和认证
- **gofumpt** - 代码格式化工具（带 `-extra` 标志）
- **testify** - 测试框架和断言库
- **mockery** - Mock 接口生成工具
- **cobra** - CLI 命令框架
- **viper** - 配置管理
- **zap** - 结构化日志库
- **certmagic** - 自动 TLS 证书管理（支持 ACME）
- **sing-tun** - TUN 接口实现

## Project Conventions

### Code Style
- **格式化工具**: 使用 `gofumpt` 进行代码格式化，运行 `hyperbole format` 或 `gofumpt -w -l -extra .`
- **命名约定**: 遵循 Go 标准命名约定
  - 包名：小写，简短
  - 导出函数/类型：首字母大写
  - 私有函数/类型：首字母小写
  - 常量：全大写，使用下划线分隔
- **代码组织**: 
  - 每个包专注于单一职责
  - 使用接口进行抽象和解耦
  - 平台特定代码使用构建标签（如 `_linux.go`, `_others.go`）

### Architecture Patterns
项目采用模块化架构，分为三个主要模块：

1. **`app/`** - 应用程序层
   - CLI 命令实现（server、client、speedtest 等）
   - 配置解析和验证
   - 服务器和客户端的高级封装
   - 内部服务：HTTP 服务器、SOCKS5、转发、TProxy、TUN 等

2. **`core/`** - 核心协议层
   - QUIC 协议实现
   - 客户端和服务器核心逻辑
   - 拥塞控制算法（BBR、Brutal）
   - 协议消息处理

3. **`extras/`** - 扩展功能层
   - 认证机制（HTTP、密码、用户名密码）
   - 流量混淆（Salamander）
   - 出站规则和 ACL
   - DNS 解析（标准、HTTPS、系统）
   - 流量嗅探和日志记录

**设计原则**:
- 接口驱动设计，便于测试和扩展
- 平台特定代码通过构建标签隔离
- 使用依赖注入提高可测试性
- 清晰的模块边界和职责划分

### Testing Strategy
- **测试框架**: 使用 `testify/assert` 进行断言
- **Mock 生成**: 使用 `mockery` 生成接口的 mock 实现（通过 `hyperbole mockgen`）
- **测试类型**:
  - 单元测试：测试单个函数或方法
  - 集成测试：在 `core/internal/integration_tests/` 中
  - 配置文件测试：使用 YAML 配置文件进行配置解析测试
- **测试文件命名**: `*_test.go`
- **测试运行**: 使用 `hyperbole test [module]` 或标准 `go test` 命令
- **测试数据**: 使用 `*_test.yaml` 文件存储测试配置

### Git Workflow
- **主分支**: `master` 分支用于稳定版本
- **提交信息**: 使用清晰的提交信息描述更改
- **代码审查**: 通过 Pull Request 进行代码审查
- **版本管理**: 遵循语义化版本控制

## Domain Context
- **协议规范**: 详细协议规范在 `PROTOCOL.md` 中定义，遵循 RFC 2119 要求语言规范
- **HTTP/3 伪装**: 服务器必须实现标准 HTTP/3 服务器，对未认证的请求表现为普通 Web 服务器
- **认证机制**: 客户端通过特殊的 HTTP/3 POST 请求到 `/auth` 端点进行认证
- **拥塞控制**: 支持多种拥塞控制算法，包括 BBR 和 Brutal
- **流量转发**: 支持多种转发模式，包括直接转发、HTTP 代理、SOCKS5 代理
- **平台支持**: 代码使用构建标签支持多平台（Linux、Windows、macOS 等）

## Important Constraints
- **Go 版本要求**: 必须使用 Go 1.23 或更高版本
- **QUIC 实现**: 使用自定义的 `apernet/quic-go` fork，而非标准库
- **协议兼容性**: 必须遵循 `PROTOCOL.md` 中定义的协议规范
- **向后兼容**: 重大更改需要考虑向后兼容性
- **性能要求**: 作为高性能代理工具，性能优化是重要考虑因素
- **安全性**: 必须正确处理 TLS 证书和认证，防止中间人攻击

## External Dependencies
- **QUIC 库**: `github.com/apernet/quic-go` - 自定义 QUIC 实现
- **TLS/证书管理**: `github.com/caddyserver/certmagic` - 自动证书管理
- **DNS 提供商**: 支持多个 DNS 提供商（Cloudflare、DuckDNS、Gandi、GoDaddy、Name.com、Vultr）
- **TUN 接口**: `github.com/apernet/sing-tun` - TUN 设备支持
- **SOCKS5**: `github.com/txthinking/socks5` - SOCKS5 协议实现
- **网络工具**: `github.com/apernet/go-tproxy` - TProxy 支持
- **日志**: `go.uber.org/zap` - 结构化日志

## 客户端和服务端
- **客户端启动**：`hysteria/app/cmd/client.go -c="hysteria/app/cmd/client_test.yaml"`
- **服务端启动**：`hysteria/app/cmd/server.go -c="hysteria/app/cmd/server_test.yaml"`
