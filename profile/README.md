<p align="center">
  <a href="https://www.wxblockchain.com/"><img src="https://raw.githubusercontent.com/china-wanxiang-blockchain/.github/main/profile/wanxiang-blockchain.png" width="230" alt="万向区块链 · Wanxiang Blockchain"></a>
</p>

<h1 align="center">万向区块链开源项目 · Wanxiang Blockchain Open Source</h1>

<p align="center">
  <a href="https://www.wxblockchain.com/">公司官网 · Website</a> ·
  <a href="https://github.com/orgs/china-wanxiang-blockchain/repositories">全部仓库 · Repositories</a> ·
  <a href="https://github.com/china-wanxiang-blockchain/.github/blob/main/CONTRIBUTING.md">参与贡献 · Contribute</a>
</p>

## Nova · Go 开发工具库

上海万向区块链股份公司维护的 Nova 系列面向 Go 服务开发。各模块独立发布，可按需引入。比如，使用 `nova-log` 记录结构化日志，再通过 `nova-trace` 把日志与请求链路关联起来。

Nova is a collection of Go modules maintained by Wanxiang Blockchain. Install each module independently, or combine structured logging with OpenTelemetry to follow a request across services.

| 模块 · Module | 用途 | What it does |
| --- | --- | --- |
| [nova-log](https://github.com/china-wanxiang-blockchain/nova-log) | 统一 Zap、Logrus 和 Zerolog 日志接口 | Structured logging across three backends |
| [nova-trace](https://github.com/china-wanxiang-blockchain/nova-trace) | 用 OpenTelemetry 追踪请求，关联日志 | Distributed tracing and log correlation |
| [nova-cache](https://github.com/china-wanxiang-blockchain/nova-cache) | 使用内存或 Redis 缓存数据、限制请求频率 | In-memory and Redis caching and rate limiting |
| [nova-oss](https://github.com/china-wanxiang-blockchain/nova-oss) | 通过 MinIO 或阿里云 OSS 上传、下载文件 | Object storage with MinIO and Alibaba Cloud OSS |
| [nova-snowflake](https://github.com/china-wanxiang-blockchain/nova-snowflake) | 用雪花算法生成分布式 ID | Distributed ID generation |
| [nova-orm](https://github.com/china-wanxiang-blockchain/nova-orm) | 通过 GORM 插件设置 ID 和时间戳 | GORM plugins for IDs and timestamps |
| [nova-captcha](https://github.com/china-wanxiang-blockchain/nova-captcha) | 接入图形、滑块和通知验证码 | Image, slider and notification verification |
| [nova-common](https://github.com/china-wanxiang-blockchain/nova-common) | 复用请求、响应和错误码类型 | Shared types, error codes and utilities |

### 试用结构化日志 · Try structured logging

在 Go 模块中安装日志包，或直接查看[完整示例](https://github.com/china-wanxiang-blockchain/nova-log/blob/main/examples/main.go)。
Run this command in a Go module, then use the snippet in your Go program.

```sh
go get github.com/china-wanxiang-blockchain/nova-log/pkg/nlog
```

```go
package main

import "github.com/china-wanxiang-blockchain/nova-log/pkg/nlog"

func main() {
    cfg := nlog.DefaultConfig()
    cfg.Level = nlog.InfoLevel
    if err := nlog.Init(cfg); err != nil {
        panic(err)
    }
    defer nlog.Close()
    nlog.Info("service started", nlog.String("service", "demo"))
}
```

### 社区 · Community

- 在对应仓库提交 Issue 或 Pull Request。欢迎使用中文或英文。 / Issues and pull requests are welcome in Chinese or English.
- 发现安全漏洞请按[安全指南](https://github.com/china-wanxiang-blockchain/.github/blob/main/SECURITY.md)私下报告。 / Please report vulnerabilities privately.
- Nova 各模块的许可条款见对应仓库的 `LICENSE` 和 `NOTICE`。 / See each module’s license and notices for terms.
