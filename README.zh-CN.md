<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
    <img alt="hoshi-build — Go 与 npm 确定性构建、测试与多进程开发 CLI" src="docs/assets/banner-light.svg" width="100%">
  </picture>

  <p>
    <a href="README.md">繁體中文</a> ·
    <a href="README.en.md">English</a> ·
    <strong>简体中文</strong> ·
    <a href="README.ja.md">日本語</a>
  </p>

  <p>
    <a href="https://github.com/Hoshivel/hoshi-build/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Hoshivel/hoshi-build/ci.yml?branch=main&label=CI&style=flat-square&color=10b981" alt="CI 状态"></a>
    <a href="https://github.com/Hoshivel/hoshi-build/releases/latest"><img src="https://img.shields.io/github/v/release/Hoshivel/hoshi-build?style=flat-square&color=d97706&label=Release" alt="最新版本"></a>
    <img src="https://img.shields.io/badge/Build-CGO__ENABLED%3D0-1e242c?style=flat-square" alt="CGO_ENABLED=0">
    <img src="https://img.shields.io/badge/Targets-Linux%20%C2%B7%20macOS%20%C2%B7%20Windows-0e7490?style=flat-square" alt="跨平台支持">
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-363f4a?style=flat-square" alt="Apache-2.0 许可"></a>
  </p>

  <p>
    <strong>面向 Go、Go + npm 与静态前端仓库的确定性构建、验证、发布溯源与多进程开发工具。</strong><br>
    一份严格校验的 <code>.hoshi-build.yaml</code> 统一跨平台静态编译、ELF 检查、SHA-256 发布描述子与本地多进程开发。
  </p>
</div>

---

## 快速开始

```sh
hoshi setup                                      # 安装 Go 模块与 npm 依赖
hoshi check                                      # 检查配置与仓库结构
hoshi test                                       # gofmt → vet → build → test → npm scripts
hoshi build -target linux/amd64,windows/amd64    # 多平台静态交叉编译并输出 .release.json
hoshi dev -open                                  # 前台并发运行开发进程，端口就绪后打开浏览器
hoshi run [名称]                                 # 列出或执行自定义命令
```

---

## 实机终端输出

![hoshi check 与 hoshi test 实际输出](docs/screenshots/cli-check-test.png)

![hoshi build 多目标静态构建与 .release.json 描述子](docs/screenshots/cli-build-provenance.png)

![hoshi run 与 hoshi dev 多进程输出](docs/screenshots/cli-dev-run.png)

---

## 核心保障

- **强制静态构建规则**：固定使用 `CGO_ENABLED=0`、`-mod=readonly`、`-buildvcs=true`、`-trimpath` 与 `-ldflags "-s -w"`，Linux ELF 产物自动校验无 `PT_INTERP`。
- **发布描述子与 VCS 溯源**：每个 Go / `go-npm` 产物旁生成 `<产物名>.release.json`（`hoshi.release/v1`），回读二进制内嵌的真实 Go 版本、40 位完整 Git commit、SHA-256 哈希与协议依赖清单。
- **诚实测试流水线**：`gofmt -l` 零容忍；缺少 C 工具链无法运行 `-race` 时明确降级为 `-count 2`，绝不虚报竞态检查通过。
- **可控的多进程前台开发**：`hoshi dev` 将子进程留在同一终端并附对齐前缀，`Ctrl+C` 优雅中断并在 5 秒后通过 Windows Job Object / Unix 进程组清理整棵进程树。
- **Windows 一键校验安装**：内置 `hoshi env path` 安全管理当前用户 PATH，Windows PowerShell 安装脚本见主文档 [`README.md`](README.md#windows複製貼上安裝powershell)。

完整配置键位与命令细节请查阅 [`README.md`](README.md) 与 [`docs/config.md`](docs/config.md)。

## 许可证

采用 [Apache License 2.0](LICENSE) 开源发布。
