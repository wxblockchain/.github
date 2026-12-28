<p align="center">
  <a href="https://www.wxblockchain.com/"><img src="https://raw.githubusercontent.com/wxblockchain/.github/main/profile/wanxiang-blockchain.png" width="230" alt="万向区块链 · Wanxiang Blockchain"></a>
</p>

<h1 align="center">万向区块链开源项目 · Wanxiang Blockchain Open Source</h1>

<p align="center">
  <a href="https://www.wxblockchain.com/">公司官网 · Website</a> ·
  <a href="https://github.com/orgs/wxblockchain/repositories">全部仓库 · Repositories</a> ·
  <a href="https://github.com/wxblockchain/.github/blob/main/CONTRIBUTING.md">参与贡献 · Contribute</a>
</p>

## 前端工程 · Frontend Engineering

万向区块链全栈团队开源的工程脚手架与前端基础工具，覆盖 Web 中后台、小程序 / H5、React Native 和 Flutter 等场景。

### 应用脚手架 · Application Scaffolds

| 项目 · Project | 平台 · Platform | 用途 | What it does |
| --- | --- | --- | --- |
| [vite-scaffold](https://github.com/wxblockchain/vite-scaffold) | Web 中后台 | React 18 + Vite + TypeScript 中后台管理系统前端脚手架 | React 18 admin dashboard scaffold built with Vite and TypeScript |
| [h5-miniapp-scaffold](https://github.com/wxblockchain/h5-miniapp-scaffold) | 小程序 / H5 | Taro + React + TypeScript 多端小程序与 H5 应用脚手架 | Cross-platform mini program and H5 scaffold built with Taro, React and TypeScript |
| [rn-scaffold](https://github.com/wxblockchain/rn-scaffold) | React Native | React Native + TypeScript 移动端应用脚手架 | React Native mobile app scaffold with TypeScript |
| [flutter-scaffold](https://github.com/wxblockchain/flutter-scaffold) | Flutter | Flutter 移动端应用脚手架 V2，内置 wx_fcs 组件库 | Flutter mobile app scaffold V2 with the bundled wx_fcs component library |

### 前端工具 · Frontend Utilities

| 项目 · Project | 用途 | What it does |
| --- | --- | --- |
| [refresh-token](https://github.com/wxblockchain/refresh-token) | Axios Token 自动续期工具，在 Token 到期前自动续期 | Axios token-refresh utility that renews tokens before expiry |

## Nova · Go 开发工具库

上海万向区块链股份公司维护的 Nova 系列面向 Go 服务开发。各模块独立发布，可按需引入。比如，使用 `nova-log` 记录结构化日志，再通过 `nova-trace` 把日志与请求链路关联起来。

Nova is a collection of Go modules maintained by Wanxiang Blockchain. Install each module independently, or combine structured logging with OpenTelemetry to follow a request across services.

| 模块 · Module | 用途 | What it does |
| --- | --- | --- |
| [nova-log](https://github.com/wxblockchain/nova-log) | 统一 Zap、Logrus 和 Zerolog 日志接口 | Structured logging across three backends |
| [nova-trace](https://github.com/wxblockchain/nova-trace) | 用 OpenTelemetry 追踪请求，关联日志 | Distributed tracing and log correlation |
| [nova-cache](https://github.com/wxblockchain/nova-cache) | 使用内存或 Redis 缓存数据、限制请求频率 | In-memory and Redis caching and rate limiting |
| [nova-oss](https://github.com/wxblockchain/nova-oss) | 通过 MinIO 或阿里云 OSS 上传、下载文件 | Object storage with MinIO and Alibaba Cloud OSS |
| [nova-snowflake](https://github.com/wxblockchain/nova-snowflake) | 用雪花算法生成分布式 ID | Distributed ID generation |
| [nova-orm](https://github.com/wxblockchain/nova-orm) | 通过 GORM 插件设置 ID 和时间戳 | GORM plugins for IDs and timestamps |
| [nova-captcha](https://github.com/wxblockchain/nova-captcha) | 接入图形、滑块和通知验证码 | Image, slider and notification verification |
| [nova-common](https://github.com/wxblockchain/nova-common) | 复用请求、响应和错误码类型 | Shared types, error codes and utilities |

### 安装与升级 · Installation and upgrades

在项目中按需安装。下表列出使用 `github.com/wxblockchain` 路径的首批稳定版本。迁移旧项目时，请同步更新源代码中的 Nova 导入路径和版本，运行 `go mod tidy` 后重新编译。

Install only the packages you need. For an existing project, update Nova imports and versions together, then run `go mod tidy` and rebuild. Earlier tags retain their original module paths.

| 包路径 · Package | 版本 · Version |
| --- | --- |
| `github.com/wxblockchain/nova-log/pkg/nlog` | [v0.1.1](https://github.com/wxblockchain/nova-log/releases/tag/v0.1.1) |
| `github.com/wxblockchain/nova-trace/pkg/ntrace` | [v0.1.1](https://github.com/wxblockchain/nova-trace/releases/tag/v0.1.1) |
| `github.com/wxblockchain/nova-cache/cache` | [v0.2.1](https://github.com/wxblockchain/nova-cache/releases/tag/v0.2.1) |
| `github.com/wxblockchain/nova-oss/pkg/wos` | [v0.1.1](https://github.com/wxblockchain/nova-oss/releases/tag/v0.1.1) |
| `github.com/wxblockchain/nova-snowflake/snowflake` | [v1.0.1](https://github.com/wxblockchain/nova-snowflake/releases/tag/v1.0.1) |
| `github.com/wxblockchain/nova-orm/pkg/orm/plugin` | [v1.0.2](https://github.com/wxblockchain/nova-orm/releases/tag/v1.0.2) |
| `github.com/wxblockchain/nova-captcha/captcha` | [v0.1.1](https://github.com/wxblockchain/nova-captcha/releases/tag/v0.1.1) |
| `github.com/wxblockchain/nova-common/tea` | [v0.6.1](https://github.com/wxblockchain/nova-common/releases/tag/v0.6.1) |

使用 v0 插件的项目请搭配 `nova-orm/orm/plugin@v0.1.1` 和 `nova-snowflake/snowflake@v0.2.1`。
For the v0 ORM plugin, pin both v0 modules as a pair.

### 试用结构化日志 · Try structured logging

在 Go 模块中安装日志包，或直接查看[完整示例](https://github.com/wxblockchain/nova-log/blob/main/examples/main.go)。
Run this command in a Go module, then use the snippet in your Go program.

```sh
go get github.com/wxblockchain/nova-log/pkg/nlog@v0.1.1
```

```go
package main

import "github.com/wxblockchain/nova-log/pkg/nlog"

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
- 发现安全漏洞请按[安全指南](https://github.com/wxblockchain/.github/blob/main/SECURITY.md)私下报告。 / Please report vulnerabilities privately.
- Nova 各模块的许可条款见对应仓库的 `LICENSE` 和 `NOTICE`。 / See each module’s license and notices for terms.
