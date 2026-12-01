---
name: font-subset
description: 在本地用 HarfBuzz 把字体裁剪成子集（只保留指定字符集），输出 TTF / WOFF2。从 GitHub Releases 下载预编译的 font-subset 单文件 CLI（Linux / macOS / Windows，x86_64 与 arm64），无需编译、无 CGO、无运行时依赖；适用于只需要命令行子集化、不想部署 PHP Web 服务的程序与 Agent。
---

# font-subset CLI

HarfBuzz 子集化引擎经纯 Go 绑定编译进单个静态可执行文件。它只做一件事：**读一个字体 + 读一个字符集文件 → 写出一个更小的字体**。

产物完全离线：不联网、不起服务、不写临时数据库，因此可以安全地放进构建流程、容器或 CI 里反复调用。

## 什么时候用它

- 项目里已有 `.ttf` / `.otf`，想裁到页面实际用到的字符，压体积。
- 需要可复现、无网络的子集化步骤（CI、Docker、本机构建）。
- 只想要 CLI，不想部署仓库里的 PHP Web 站点。

不适用于：需要浏览器直接 POST 拿字体——那种场景用本项目的 Web 版（README 的「HTTP API」章节）或 `API.md`。

## 一、确认平台

```bash
uname -s          # Linux / Darwin
uname -m          # x86_64 / arm64 / aarch64
```

```powershell
# Windows
$env:PROCESSOR_ARCHITECTURE   # AMD64 / ARM64
```

| 平台 | 资产 | 解压后目录 |
|---|---|---|
| Linux x86_64 | `font-subset-linux-amd64.tar.gz` | `font-subset-linux-amd64/` |
| Linux arm64（ARM 服务器、Apple Silicon 容器） | `font-subset-linux-arm64.tar.gz` | `font-subset-linux-arm64/` |
| macOS Intel | `font-subset-darwin-amd64.tar.gz` | `font-subset-darwin-amd64/` |
| macOS Apple Silicon | `font-subset-darwin-arm64.tar.gz` | `font-subset-darwin-arm64/` |
| Windows x64 | `font-subset-windows-amd64.zip` | `font-subset-windows-amd64/` |
| Windows ARM64 | `font-subset-windows-arm64.zip` | `font-subset-windows-arm64/` |

资产名不带版本号，`releases/latest/download/<资产>` 永远指向最新版，可以直接写死在脚本里：

```text
https://github.com/hochenggang/WebFontSubsetter/releases/latest/download/<资产>
```

## 二、下载、校验、解压（一次性）

```bash
set -euo pipefail
BASE=https://github.com/hochenggang/WebFontSubsetter/releases/latest/download

os=$(uname -s | tr '[:upper:]' '[:lower:]')     # linux / darwin
arch=$(uname -m)
if [ "$arch" = "aarch64" ]; then arch=arm64; fi  # 部分 Linux 发行版这么写

asset="font-subset-${os}-${arch}.tar.gz"
tmp=$(mktemp -d)
curl -fsSL "$BASE/$asset"           -o "$tmp/$asset"
curl -fsSL "$BASE/SHA256SUMS.txt"   -o "$tmp/SHA256SUMS.txt"

# 校验和：Linux 用 sha256sum，macOS 用 shasum
expected=$(awk -v a="$asset" '$2==a {print $1}' "$tmp/SHA256SUMS.txt")
if command -v sha256sum >/dev/null 2>&1; then actual=$(sha256sum "$tmp/$asset"); else actual=$(shasum -a 256 "$tmp/$asset"); fi
actual=${actual%% *}
[ -n "$expected" ] && [ "$expected" = "$actual" ] || { echo "校验失败"; exit 1; }

tar -xzf "$tmp/$asset" -C "$tmp"
install -m 755 "$tmp/font-subset-${os}-${arch}/font-subset" /usr/local/bin/font-subset
font-subset --version
```

```powershell
# Windows
$base  = 'https://github.com/hochenggang/WebFontSubsetter/releases/latest/download'
$arch  = if ($env:PROCESSOR_ARCHITECTURE -eq 'ARM64') { 'arm64' } else { 'amd64' }
$asset = "font-subset-windows-$arch.zip"
$tmp   = Join-Path $env:TEMP 'font-subset'
New-Item -ItemType Directory -Force $tmp | Out-Null
Invoke-WebRequest "$base/$asset" -OutFile "$tmp\$asset"
Expand-Archive "$tmp\$asset" -DestinationPath $tmp -Force
& "$tmp\font-subset-windows-$arch\font-subset.exe" --version
```

装不了 `/usr/local/bin`（无 root）时换成 `~/.local/bin` 或直接把目录里的二进制按绝对路径调用。

## 三、调用

```bash
printf '%s' '你好世界abc' > chars.txt        # 要保留的字符，UTF-8，无需去重

font-subset \
  --input NotoSansSC-Regular.ttf \
  --text-file chars.txt \
  --output out.woff2 \
  --format woff2 \
  --timeout 30
```

| 参数 | 必填 | 说明 |
|---|---|---|
| `--input` | ✅ | 原始字体（TTF / OTF / TTC），≤ 50MB |
| `--text-file` | ✅ | UTF-8 字符集文件；控制字符自动剔除，重复字符自动去重 |
| `--output` | ✅ | 输出字体路径 |
| `--format` | | `ttf` / `woff2`，默认 `woff2` |
| `--timeout` | | 秒；`<= 0` 不限，默认 `30` |
| `--version` | | 打印版本号后退出 |

> 字符集走文件而不是命令行参数，是为了避开参数长度上限与引号转义问题；中文、emoji、生僻字直接写进文件即可。

退出码：`0` 成功 / `1` 未分类错误 / `2` 参数错误 / `3` 输入不可读 / `4` 子集化失败 / `5` 输出不可写 / `6` 超时。

## 四、确认结果

```bash
head -c 4 out.woff2 | od -An -tx1      # 77 4f 46 32 → "wOF2"
head -c 4 out.ttf   | od -An -tx1      # 00 01 00 00 → TrueType
ls -l NotoSansSC-Regular.ttf out.woff2 # 后者应明显更小
```

输出为空、魔数不符或体积没下降，按退出码判断是哪一步失败，不要假设成功。

## Agent 执行要点

1. **先判平台再下载**：`uname -m` 返回 `aarch64` 要映射成 `arm64`，别下错架构导致 "cannot execute binary file"。
2. **下载到临时目录**，用完即弃，不要往用户项目里塞二进制。
3. **字符集 = 要保留的字符并集**，不是待排版的正文；HarfBuzz 自己处理复合字形、GSUB/GPOS 依赖，不用手工补齐变体字符。
4. **默认 30 秒上限**：全量 CJK 字体 + 上万字符会超时，要么减字符，要么 `--timeout 0`。
5. **macOS** 用 `curl` 下载不会带 quarantine 标记，可直接运行；若二进制来自浏览器下载被 Gatekeeper 拦截，`xattr -d com.apple.quarantine <二进制>`。
6. **跑不动二进制时**（受限沙箱、无执行权限、架构不符），退回本项目的 HTTP API（仓库里的 `API.md`），能力等价，只是需要联网。
7. 归档内含 `LICENSE` 与本文，可随项目一起分发；归档不含字体文件，字体授权由使用者自行确认。
