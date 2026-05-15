# go-auth-kit

`go-auth-kit` 是一个面向 Go / Kratos 项目的认证工具库，当前核心包为 `auth`。它提供 JWT 访问令牌、AES-CBC 刷新令牌、Kratos 客户端/服务端认证中间件，以及基于 Redis 的令牌白名单、黑名单和登录限制管理能力。

## 功能特性

- `auth.Server`：Kratos 服务端 JWT 中间件，从 `Authorization: Bearer <token>` 中解析令牌并写入 `context.Context`。
- `auth.Client`：Kratos 客户端 JWT 中间件，按配置签发请求令牌并写入请求头。
- `AuthRepo`：封装访问令牌签发、刷新令牌签发、令牌刷新、解码和有效性校验。
- `TokenManager`：使用 Redis 管理用户令牌、黑名单、登录限制和过期令牌清理。
- `Payload` / `Claims`：提供用户、平台、登录方式、登录限制和令牌类型等认证载荷。
- Protobuf 枚举和 Kratos errors：定义登录平台、登录方式、登录限制、令牌类型和认证错误码。

## 安装

```bash
go get github.com/ikaiguang/go-auth-kit
```

导入当前核心包：

```go
import auth "github.com/ikaiguang/go-auth-kit/auth"
```

## 快速开始

签发一组访问令牌和刷新令牌：

```go
package main

import (
	"context"
	"log"

	kratoslog "github.com/go-kratos/kratos/v2/log"
	auth "github.com/ikaiguang/go-auth-kit/auth"
)

func main() {
	ctx := context.Background()
	repo, err := auth.NewAuthRepo(auth.Config{
		SignCrypto:    auth.NewSignEncryptor("access-token-sign-key"),
		RefreshCrypto: auth.NewCBCCipher("0123456789abcdef0123456789abcdef"),
	}, kratoslog.DefaultLogger, nil)
	if err != nil {
		log.Fatal(err)
	}

	claims := auth.GenAuthClaimsByAuthPayload(&auth.Payload{
		UserID:      1001,
		LoginType:   auth.LoginTypeEnum_USERNAME_AND_PASSWORD,
		LoginLimit:  auth.LoginLimitEnum_ONLY_ONE,
		TokenType:   auth.TokenTypeEnum_USER,
	}, 0)

	tokens, err := repo.SignToken(ctx, claims)
	if err != nil {
		log.Fatal(err)
	}
	_ = tokens.AccessToken
	_ = tokens.RefreshToken
}
```

在 Kratos 服务端启用认证中间件时，可组合 `Server`、`WithClaims` 和 `WithAccessTokenValidator`：

```go
middleware := auth.Server(
	repo.JWTSigningKeyFunc,
	auth.WithSigningMethod(repo.JWTSigningMethod()),
	auth.WithClaims(repo.JWTSigningClaims),
	auth.WithAccessTokenValidator(repo.VerifyAccessToken, auth.MustUserTokenType),
)
_ = middleware
```

如需 Redis 白名单、黑名单和登录限制能力，创建 `TokenManager` 并传入 `NewAuthRepo`；如果传入 `nil`，`AuthRepo` 仍可签发和解析令牌，但不会检查 Redis 中的令牌状态。

## 目录结构

```text
.
├── auth/                     # 认证工具包，包含 JWT、刷新令牌、Kratos 中间件和 Redis TokenManager
├── docs/                     # 文档索引和环境协作说明
├── AGENTS.md                 # 仓库协作与代码生成规则
├── Makefile                  # 本地命令、生成工具安装和 proto 格式化入口
├── README_CODING_STANDARDS.md # Go 编码规范参考
└── README_GITFLOW.md         # Git 协作流程参考
```

## 包说明

| 包 | 导入路径 | 说明 |
| --- | --- | --- |
| [`auth`](auth/README.md) | `github.com/ikaiguang/go-auth-kit/auth` | JWT 认证、刷新令牌、Kratos 中间件、Redis 令牌管理和认证错误定义 |

当前仓库扫描结果中，仍包含 Go 文件的项目源码目录只有 `auth/`。

## 常用命令

```bash
make init
make generate
go test ./...
go vet ./...
make format-protobuf
```

说明：

- `make init` 会安装 Kratos、Protobuf、Wire、mockgen、golangci-lint 等本地工具。
- `make generate` 当前只保留 `go generate ./...` 的注释占位，不会实际生成代码。
- `make format-protobuf` 使用 `clang-format` 格式化仓库中的 `.proto` 文件。

## 文档

- [docs/README.md](docs/README.md)：文档索引和阅读建议。
- [auth/README.md](auth/README.md)：`auth` 包定位、核心 API、示例和注意事项。
- [README_CODING_STANDARDS.md](README_CODING_STANDARDS.md)：Go 编码规范参考。
- [README_GITFLOW.md](README_GITFLOW.md)：Git 协作流程参考。

## 安全注意事项

- 生产环境必须使用足够强度的签名密钥和刷新令牌加密密钥，不要复用示例字符串。
- 不要把访问令牌、刷新令牌、Redis 地址、账号、密码或私有仓库凭据写入日志、README、issue 或公开示例。
- 使用 `TokenManager` 时，Redis 是白名单、黑名单、登录限制和过期令牌清理的状态来源；部署前需要确认 Redis 可用性、隔离策略和过期策略。
- `LoginLimitEnum_ONLY_ONE` 和 `LoginLimitEnum_PLATFORM_ONE` 会将旧访问令牌加入黑名单，调用方需要确认这符合业务登录策略。
- 当前 `auth/auth.kit.proto` 的 `go_package` 仍指向旧路径 `github.com/ikaiguang/go-kratos-kit/auth;authpkg`；公开发布或重新生成前应核对模块路径和生成命令。
- `docs/README_GO_PRIVATE.md` 包含私有环境示例，公开发布前需要脱敏或移除不适合公开的信息。

## 贡献

提交前建议执行：

```bash
gofmt -w <changed-go-files>
go test ./...
go vet ./...
git diff --check
```

修改 Proto 或 Wire 相关内容时，不要手改生成文件，应按 `Makefile` 和仓库规则重新生成。协作规则见 [AGENTS.md](AGENTS.md)，编码规范参考 [README_CODING_STANDARDS.md](README_CODING_STANDARDS.md)。

## License

本仓库包含 [Apache License 2.0](LICENSE)。
