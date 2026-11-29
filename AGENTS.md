# AGENTS.md

## 项目结构

- Go 模块为 `github.com/linkcccp/auto-uploader-telegram`；`go.mod` 要求 Go 1.27.4+，devcontainer 镜像自带匹配的工具链。
- 唯一入口：`cmd/auto-uploader-telegram/main.go`。目前没有内部包、测试、生成代码或第三方依赖。

## 常用命令

- 运行：`go run ./cmd/auto-uploader-telegram`。程序会从标准输入读取名字并阻塞等待；非交互冒烟测试需管道输入，例如 `echo test | go run ./cmd/auto-uploader-telegram`。
- 验证：`go build ./...`、`go vet ./...`、`gofmt -l .`、`go test ./...`（目前无测试）。
- 没有 Makefile、任务运行器、linter 配置或 CI，上述标准 `go` 命令就是全部工具链。

## 开发环境

- 推荐在 devcontainer 中开发（`.devcontainer/devcontainer.json`）：Go 1.27 trixie、用户 `vscode`、Go 模块与构建缓存挂载为命名卷、转发 10234 端口并标记为 "App"。
- `.vscode/launch.json` 已配置调试命令包和当前包测试，直接使用即可，无需自行猜测调试参数。
