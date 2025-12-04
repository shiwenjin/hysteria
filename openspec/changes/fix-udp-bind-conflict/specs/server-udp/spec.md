## ADDED Requirements

### Requirement: UDP 连接创建错误处理
服务端在创建 UDP 连接时，SHALL 实现错误处理和重试机制，以处理端口绑定冲突等临时错误。

#### Scenario: UDP 绑定端口冲突时自动重试
- **WHEN** 服务端尝试为 UDP 会话创建连接时发生 "address already in use" 错误
- **THEN** 系统自动重试创建连接，使用指数退避策略
- **AND** 重试次数不超过配置的最大值（默认 3 次）
- **AND** 如果所有重试都失败，记录错误并关闭会话

#### Scenario: 区分临时错误和永久错误
- **WHEN** UDP 连接创建失败
- **THEN** 系统区分临时错误（如端口冲突）和永久错误（如配置错误）
- **AND** 对临时错误进行重试
- **AND** 对永久错误立即失败，不进行重试

### Requirement: UDP 错误日志和诊断
服务端 SHALL 提供详细的 UDP 错误日志，帮助用户诊断配置问题。

#### Scenario: 详细的错误日志
- **WHEN** UDP 连接创建失败
- **THEN** 错误日志包含以下信息：
  - 客户端地址和认证 ID
  - 会话 ID
  - 目标地址
  - 错误类型和详细信息
  - 使用的 outbound 类型和配置
  - 配置建议（如果适用）

#### Scenario: 配置验证和警告
- **WHEN** 服务端启动时检测到可能导致 UDP 绑定问题的配置
- **THEN** 输出警告信息，提示用户检查配置
- **AND** 提供配置建议，帮助用户正确配置 outbound

### Requirement: Outbound 配置验证
服务端 SHALL 在启动时验证 outbound 配置的正确性。

#### Scenario: 验证 direct outbound 配置
- **WHEN** 服务端启动时加载 direct outbound 配置
- **THEN** 验证绑定地址格式是否正确
- **AND** 验证设备绑定配置是否有效（如果指定）
- **AND** 如果配置无效，在启动时报告错误

#### Scenario: 验证 outbound 配置完整性
- **WHEN** 服务端启动时
- **THEN** 验证所有 outbound 配置项都已正确设置
- **AND** 检查配置项之间的依赖关系（如不能同时绑定 IP 和设备）
- **AND** 如果发现配置问题，提供清晰的错误信息

### Requirement: DNS 解析器配置验证
服务端 SHALL 在启动时验证 DNS 解析器配置的正确性，检测无效的 DNS 服务器地址。

#### Scenario: 验证 DNS 服务器地址格式
- **WHEN** 服务端启动时加载 DNS 解析器配置
- **THEN** 验证 DNS 服务器地址格式是否正确（IP 地址或域名）
- **AND** 验证端口号是否在有效范围内（1-65535）
- **AND** 如果地址格式无效，在启动时报告错误

#### Scenario: 检测无效的 DNS 服务器地址
- **WHEN** 服务端启动时检测到可能的无效 DNS 服务器地址（如测试占位符地址）
- **THEN** 输出警告信息，提示用户检查 DNS 配置
- **AND** 提供配置建议，建议使用有效的公共 DNS 服务器（如 8.8.8.8, 1.1.1.1）
- **AND** 如果 DNS 配置明显错误，可以选择在启动时报告错误

#### Scenario: DNS 解析错误日志
- **WHEN** DNS 解析失败时
- **THEN** 错误日志包含以下信息：
  - 目标主机名
  - 使用的 DNS 服务器地址
  - 超时设置
  - 错误类型和详细信息
  - 配置建议（如果适用）

## MODIFIED Requirements

### Requirement: UDP 会话连接创建
服务端在创建 UDP 会话连接时，SHALL 处理端口绑定冲突等错误情况，并实现适当的重试机制。

#### Scenario: 成功创建 UDP 连接
- **WHEN** 服务端收到新的 UDP 会话请求
- **THEN** 成功创建 UDP 连接到目标地址
- **AND** 开始转发 UDP 数据包

#### Scenario: UDP 连接创建失败处理
- **WHEN** UDP 连接创建失败
- **THEN** 根据错误类型决定是否重试
- **AND** 如果是临时错误（如端口冲突），进行重试
- **AND** 如果是永久错误（如配置错误），立即失败并记录错误
- **AND** 关闭会话并通知客户端

