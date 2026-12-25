# 参与贡献 · Contributing

欢迎使用中文或英文提交问题、示例和代码。请在对应模块的仓库中参与讨论。安全问题请按[安全指南](https://github.com/china-wanxiang-blockchain/.github/blob/main/SECURITY.md)私下报告。

## 提交问题

先搜索已有 Issue。报告缺陷时，请提供模块版本、`go version` 输出、最小复现步骤、预期结果和实际结果。请移除日志中的密钥、内部地址和个人信息。

## 提交改动

1. Fork 目标仓库，基于默认分支创建工作分支。涉及多个版本时，先说明目标版本和兼容性影响。
2. 每个 Pull Request 解决一个问题。修改行为时，补充测试和使用示例。
3. 对改动的 Go 文件运行 `gofmt`，在模块目录运行 `go vet ./...` 和 `go test ./...`。请参考仓库 README 准备测试环境，使用隔离的测试服务。
4. 说明变更原因、关联 Issue、验证结果和未运行的测试。请只提交你有权按目标项目许可提供的内容，保留第三方声明。

## Working on a change

Use Chinese or English in the affected repository. For vulnerabilities, follow our [security policy](https://github.com/china-wanxiang-blockchain/.github/blob/main/SECURITY.md).

- Search existing issues first. Include the module version, Go version, minimal reproduction, expected behavior and actual result. Redact secrets and personal data.
- Fork the repository and branch from its default branch. Discuss compatibility changes before implementing them.
- Keep each pull request focused. Update examples and tests, format changed Go files with `gofmt`, and run `go vet ./...` and `go test ./...` with isolated test services as described in the module README.
- Link related issues and describe what you verified, including skipped or failing tests. Submit only work you have the right to contribute under the project license and retain third-party notices.
