# 文档索引

本目录收集项目使用、环境配置和协作相关文档。首次使用建议先读根目录 README，再按需要进入具体主题。

## 快速入口

| 文档 | 用途 |
| --- | --- |
| [项目 README](../README.md) | 项目介绍、安装方式、快速开始、功能概览、常用命令和发布前注意事项 |
| [auth 包文档](../auth/README.md) | JWT 认证、刷新令牌、Kratos 中间件和 Redis TokenManager 的包级用法 |
| [Go 编码规范](../README_CODING_STANDARDS.md) | Go 编码风格、测试、错误处理、命名和 lint 参考 |
| [Git 协作流程](../README_GITFLOW.md) | 分支流转、提交信息和协作流程参考 |
| [私有 Go 包配置](README_GO_PRIVATE.md) | 私有模块拉取和环境变量配置示例；公开发布前必须脱敏 |
| [Git 子模块说明](README_SUBMODULE.md) | 子模块添加、删除、分支切换和更新命令 |
| [仓库协作规则](../AGENTS.md) | 本仓库分层、生成代码、测试和文档维护规则 |

## 阅读建议

- 只想使用认证库：先读 [项目 README](../README.md)，再读 [auth 包文档](../auth/README.md)。
- 需要接入 Kratos 中间件：重点阅读 `auth.Server`、`auth.Client`、`WithClaims` 和 `WithAccessTokenValidator` 的说明。
- 需要启用 Redis 令牌状态管理：阅读 `auth/README.md` 中的 `TokenManager`、key 前缀和登录限制说明。
- 需要维护仓库：阅读 [AGENTS.md](../AGENTS.md)、[Go 编码规范](../README_CODING_STANDARDS.md) 和 [Git 协作流程](../README_GITFLOW.md)。
- 需要处理私有依赖或子模块：阅读对应专题文档，并先确认其中的域名、账号和凭据示例是否适合当前环境。

## 包级 README

当前仓库中仍包含 Go 文件的项目源码目录只有：

| 包 | 文档 | 说明 |
| --- | --- | --- |
| `auth` | [../auth/README.md](../auth/README.md) | 认证工具包，包含 JWT、刷新令牌、Kratos 中间件、Redis 令牌管理和错误定义 |

## 发布前检查

- 检查 `docs/README_GO_PRIVATE.md`、`README_GITFLOW.md` 和其他文档中是否有私有域名、账号、Token、密码、内网地址或公司专属流程需要脱敏。
- 核对 `auth/auth.kit.proto` 中的 `go_package` 是否应从旧模块路径调整到当前模块路径。
- 执行 `git diff --check`、`go test ./...` 和必要的 `go vet ./...`。
- 确认 [LICENSE](../LICENSE) 和 README 中的 License 描述符合发布要求。
