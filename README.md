<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
    <img alt="hoshi-build — Deterministic Go & npm Build, Verification, and Dev CLI" src="docs/assets/banner-light.svg" width="100%">
  </picture>

  <p>
    <strong>繁體中文</strong> ·
    <a href="README.en.md">English</a> ·
    <a href="README.zh-CN.md">简体中文</a> ·
    <a href="README.ja.md">日本語</a>
  </p>

  <p>
    <a href="https://github.com/Hoshivel/hoshi-build/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Hoshivel/hoshi-build/ci.yml?branch=main&label=CI&style=flat-square&color=10b981" alt="CI 狀態"></a>
    <a href="https://github.com/Hoshivel/hoshi-build/releases/latest"><img src="https://img.shields.io/github/v/release/Hoshivel/hoshi-build?style=flat-square&color=d97706&label=Release" alt="Latest Release"></a>
    <img src="https://img.shields.io/badge/Build-CGO__ENABLED%3D0-1e242c?style=flat-square" alt="CGO_ENABLED=0">
    <img src="https://img.shields.io/badge/Targets-Linux%20%C2%B7%20macOS%20%C2%B7%20Windows-0e7490?style=flat-square" alt="Linux macOS Windows">
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-363f4a?style=flat-square" alt="Apache-2.0 License"></a>
  </p>

  <p>
    <strong>面向 Go、Go + npm 與純前端倉庫的確定性建置、測試、發佈溯源與多行程開發工具。</strong><br>
    每個倉庫以單一 <code>.hoshi-build.yaml</code> 宣告差異，由 <code>hoshi</code> 統一執行靜態編譯、ELF 驗證、SHA-256 發佈描述子、測試流水線與前景開發行程管理。
  </p>
</div>

---

## 快速上手

```sh
hoshi setup                                      # 下載 Go 模組與安裝 npm 依賴
hoshi check                                      # 檢查設定與倉庫佈局
hoshi test                                       # gofmt → vet → build → test → npm scripts
hoshi build                                      # 建置本機目標與 .release.json
hoshi build -package                             # 打包 archive（zip / tar.gz）
hoshi build -target linux/amd64,windows/amd64    # 跨平臺靜態交叉編譯
hoshi dev -open                                  # 前景啟動開發行程並於埠就緒後開瀏覽器
hoshi run [名稱]                                 # 列出或單獨執行 commands 中的自訂命令
```

最短設定（`.hoshi-build.yaml`）：

```yaml
name: my-service
type: go
output: dist/
```

`test` 與 `dev` 預設由 `type` 推導，只寫與預設不同的鍵。完整設定規格見 [`docs/config.md`](docs/config.md)。

---

## 實機終端輸出

以下畫面均為 `hoshi` 執行真實倉庫與多行程範例所捕獲的輸出：

### 1. 靜態檢查與驗證管線（`hoshi check` · `hoshi test`）

![hoshi check 與 hoshi test 實際輸出](docs/screenshots/cli-check-test.png)

### 2. 多平臺靜態建置與 `hoshi.release/v1` 發佈描述子（`hoshi build`）

![hoshi build 多目標建置與 .release.json 描述子輸出](docs/screenshots/cli-build-provenance.png)

### 3. 自訂命令與前景多行程開發（`hoshi run` · `hoshi dev`）

![hoshi run 與 hoshi dev 多行程對齊前綴輸出](docs/screenshots/cli-dev-run.png)

---

## 子指令一覽

| 指令 | 用途 |
|---|---|
| `hoshi build` | 建置靜態產物與 `.release.json` 描述子；預設子指令 |
| `hoshi test` | 依序執行 `gofmt`、`go vet`、`go build`、`go test`、前端 script 與自訂驗證 |
| `hoshi dev` | 在前景同時執行多個開發行程，輸出對齊名稱前綴並在退出時收尾整棵行程樹 |
| `hoshi run [名稱]` | 列出或單獨執行 `.hoshi-build.yaml` `commands` 中的額外命令 |
| `hoshi env path` | 檢查 Windows 使用者 PATH；`add` 加入、`remove` 移除本執行檔目錄 |
| `hoshi fmt` | 執行 `gofmt -w`；`-check` 只檢查不改寫 |
| `hoshi clean` | 刪除建置產物；`-deps` 含 `node_modules`，`-caches` 含 Go cache，`-all` 全清 |
| `hoshi setup` | 強制執行 `go mod download`／`npm ci`（不受 `npm.install` 快取重用限制） |
| `hoshi check` | 驗證設定檔語法、未知鍵、目錄結構與 `.gitignore` |
| `hoshi init` | 依目前倉庫現況產生初始設定檔 |

完整旗標請執行 `hoshi help`。

---

## 專案型別與產物形狀

| `type` | 適用場景 | 預設產物 | 發佈描述子 |
|---|---|---|---|
| `go` | 純後端／CLI 服務 | `dist/<name>-<os>-<arch>`（含 `include` 時為同名目錄） | `<產物名>.release.json` |
| `go-npm` | Go 後端＋隨附前端資產 | `dist/<name>-<os>-<arch>/`（含執行檔與 `web/`） | `<目錄名>.release.json` |
| `npm` | 純前端／靜態網站 | `dist/` 靜態檔案 | 不產生 |

產物形狀由 target 的檔案數決定：只有執行檔時輸出單檔；含前端或 `include` 時輸出目錄。每個 Go／`go-npm` 產物旁邊均產出一份 `<產物名>.release.json`（`hoshi.release/v1`），記載完整 40 字元 commit、`dirty` 狀態、建置編譯器版本、完整 artifact SHA-256 與實際連結的協定清單，供灰度放量核對「要放的是不是驗過的那一份」。詳見 [`docs/config.md`](docs/config.md) §4.1。

---

## 強制規則與品質契約

- **不可繞過的靜態建置旗標**：Go 建置固定套用 `CGO_ENABLED=0`、`-mod=readonly`、`-buildvcs=true`、`-trimpath` 與 `-ldflags "-s -w"`；`go.ldflags` 僅可追加。
- **發佈工具鏈釘選與回讀**：發佈編譯器由 `internal/toolchain/policy.json` 固定，僅套用於該次建置子行程，並在寫入描述子前讀回每個執行檔內的實際 Go 版本與 VCS 資訊，不修改主機環境。
- **VCS 溯源一致性**：新 Go 產物必須取得完整 Git commit 與工作樹狀態，且組裝完成後逐檔讀回的 `vcs.revision`／`vcs.modified` 必須相符；缺失或建置中來源異動一律失敗，不補造 revision。`-no-verify` 只影響靜態連結檢查。
- **ELF 靜態連結核對**：Linux ELF 產物建置後自動檢查不含 `PT_INTERP`；非 ELF 目標明示未檢查。
- **零寬容格式化與誠實競態降級**：`gofmt -l` 有任何輸出即失敗；`-race` 缺少 C toolchain 時明示降級改跑 `-count 2`，絕不宣稱已完成競態偵測。
- **嚴格設定解析**：YAML 與 JSON 未知鍵直接報錯並標示路徑與行號。

## `hoshi dev` 行程管理

- 所有開發行程留在同一前景終端機，輸出附固定寬度名稱前綴與顏色區分。
- 收到 `Ctrl+C` 先送中斷訊號，5 秒後強制終止仍存活的整棵子行程樹（Windows 使用 Job Object，Unix 使用獨立行程群組）。
- 任一行程意外結束時自動停止整組行程。
- 啟動前檢查宣告的監聽埠是否被占用；`-open` 等待目標 loopback 埠就緒後才開啟瀏覽器。

---

## 安裝

### Windows：複製貼上安裝（PowerShell）

適用 Windows x64，無需系統管理員或 Go。開啟 PowerShell，把下方整段複製貼上。
它會從最新 release 下載，核對 SHA-256，直接安裝為
`%LOCALAPPDATA%\Programs\hoshi\bin\hoshi.exe`，再由 hoshi 設定使用者 PATH。
`env path` 需要包含此功能的新版本；發布舊版時會在替換現有安裝前停止。

<!-- hoshi-windows-install:start -->
```powershell
& {
  $ErrorActionPreference = 'Stop'
  $bin = Join-Path $env:LOCALAPPDATA 'Programs\hoshi\bin'
  $release = Invoke-RestMethod 'https://api.github.com/repos/Hoshivel/hoshi-build/releases/latest'
  $asset = $release.assets | Where-Object name -eq 'hoshi-windows-amd64.exe'
  $descriptor = $release.assets | Where-Object name -eq 'hoshi-windows-amd64.exe.release.json'
  if (!$asset -or !$descriptor) { throw '此版本沒有 Windows x64 安裝檔或完整性描述子。' }
  New-Item -ItemType Directory -Force -Path $bin | Out-Null
  $exe = Join-Path $bin 'hoshi.exe'
  $download = Join-Path $bin ('hoshi-download-' + [guid]::NewGuid().ToString('N') + '.exe')
  try {
    Invoke-WebRequest -UseBasicParsing -Uri $asset.browser_download_url -OutFile $download
    $sha = [string](Invoke-RestMethod $descriptor.browser_download_url).artifact.sha256
    if ($sha -notmatch '^[0-9a-fA-F]{64}$' -or (Get-FileHash -Algorithm SHA256 -LiteralPath $download).Hash -ine $sha) {
      throw '下載內容的 SHA-256 不符，現有安裝未替換。'
    }
    try { & $download env path --help *> $null } catch { throw '請先使用支援 env path 的新版 hoshi。' }
    if ($LASTEXITCODE -ne 0) { throw '請先使用支援 env path 的新版 hoshi。' }
    if (Test-Path -LiteralPath $exe) { [IO.File]::Replace($download, $exe, [NullString]::Value) }
    else { [IO.File]::Move($download, $exe) }
    & $exe env path add
    if ($LASTEXITCODE -ne 0) { throw 'hoshi 已下載；使用者 PATH 設定失敗，請按上方訊息處理。' }
    if (($env:Path -split ';') -notcontains $bin) { $env:Path = $bin + ';' + $env:Path }
    hoshi version
  } finally {
    if (Test-Path -LiteralPath $download) { Remove-Item -LiteralPath $download -Force }
  }
}
```
<!-- hoshi-windows-install:end -->

下載時的 `-OutFile` 已指定名稱，不必手動改名。重新執行同一段即可更新；下載或雜湊核對
失敗時保留舊安裝，替換時若檔案正在使用會報錯，先結束正在執行的 hoshi 再重試。

這段同時更新目前 PowerShell 的 PATH，所以結尾可直接執行 `hoshi version`。
其他已開啟的終端不會繼承子行程的環境；請完全關閉終端程式後重新開啟。
若版本與剛安裝的不同，用 `Get-Command hoshi -All` 檢查是否還有其他安裝路徑。

已自行下載到固定目錄時，也可直接使用原生環境命令，不需要專案設定檔：

```powershell
$exe = "$env:LOCALAPPDATA\Programs\hoshi\bin\hoshi.exe"
& $exe env path add
& $exe env path status
```

它只管理目前使用者的 PATH，保留其他項目及原登錄型別；`remove` 只移除本執行檔所在
目錄，不刪除檔案。新增加的目錄不會改動既有項目的排序。

需要移除此安裝目錄的 PATH 項目時，才執行：

```powershell
& "$env:LOCALAPPDATA\Programs\hoshi\bin\hoshi.exe" env path remove
```

### Linux x64 / macOS / 原始碼自舉

下載 Linux x64 release 單檔：

```sh
curl -fsSLO https://github.com/Hoshivel/hoshi-build/releases/latest/download/hoshi-linux-amd64
sudo install -m 0755 hoshi-linux-amd64 /usr/local/bin/hoshi
hoshi version
```

支援 `linux/amd64`、`linux/arm64`、`darwin/amd64`、`darwin/arm64`、`windows/amd64` 五個 release 目標。從原始碼自舉：

```sh
git clone https://github.com/Hoshivel/hoshi-build.git
cd hoshi-build
go build -o hoshi ./cmd/hoshi
sudo install -m 0755 hoshi /usr/local/bin/
```

自舉產物只用來執行 `hoshi build`；合規出貨產物由 `hoshi` 自己建置。

---

## 責任邊界與開發驗證

- 工具只認專案 `type`，不認倉庫名稱；業務差異寫入各倉庫設定。
- 本工具只負責建置與驗證產物，不負責部署。
- 不依賴平臺執行期 SDK；目前唯一第三方 Go 相依為 `gopkg.in/yaml.v3`。

本機開發驗證：

```sh
go build ./... && go vet ./... && gofmt -l . && go test -race ./...
go run ./cmd/hoshi build
go run ./cmd/hoshi test
```

## 授權

以 [Apache License 2.0](LICENSE) 釋出。
