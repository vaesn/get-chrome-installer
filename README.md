# Google Chrome Offline Installers (Auto Update)

> Windows x64 / Windows ARM64 / macOS x64 — Stable 离线安装包，以及整合 [chrome_plus](https://github.com/Bush2021/chrome_plus) 的 Windows 便携版 `.7z`，定时同步 Google Update 服务并发布到本仓库 Release。

[打开最新 Release](https://github.com/vaesn/get-chrome-installer/releases/latest)

## Latest Stable

| Platform | Version | Size | Google Direct | GitHub Release Mirror | SHA-256 |
| -------- | ------- | ---- | ------------- | --------------------- | ------- |
| **Windows x64** | `159.0.8154.113` | 518.21 MB | [dl.google.com](https://dl.google.com/release2/chrome/heozedttcijaqlsmbnaqw5ksja_159.0.8154.113/159.0.8154.113_chrome_installer_uncompressed.exe) | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/x64_159.0.8154.113_chrome_installer_uncompressed.exe) | <details><summary><code>4e16a0e8bc94b24c…</code></summary><code>4e16a0e8bc94b24c0218ddc69caf5cb1c053026f4d4249a242e65dc3e965137c</code></details> |
| **Windows ARM64** | `159.0.8154.113` | 423.37 MB | [dl.google.com](https://dl.google.com/release2/chrome/acthc42zhiquf2n5l475c7ptb4qa_159.0.8154.113/159.0.8154.113_chrome_installer_uncompressed.exe) | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/arm64_159.0.8154.113_chrome_installer_uncompressed.exe) | <details><summary><code>32d1b88b206344a7…</code></summary><code>32d1b88b206344a779ed6f92032ed16ac9280516eca733bbc22467513c2531f7</code></details> |
| **macOS x64** | `159.0.8154.113` | 277.65 MB | [dl.google.com](https://dl.google.com/release2/chrome/khtsgx7k5hrysnek3qemxf6x4a_159.0.8154.113/GoogleChrome-159.0.8154.113.dmg) | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/x64_GoogleChrome-159.0.8154.113.dmg) | <details><summary><code>a4b3302405cf72a2…</code></summary><code>a4b3302405cf72a2b213a878506113bbcbf6b31785c1336622b12b97e8f6337c</code></details> |
| **Windows x64 (Chrome++)** | `159.0.8154.113` | N/A | — | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/x64_159.0.8154.113_chrome.7z) | N/A |
| **Windows ARM64 (Chrome++)** | `159.0.8154.113` | N/A | — | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/arm64_159.0.8154.113_chrome.7z) | N/A |

> 带 **(Chrome++)** 后缀的行为整合 [chrome_plus](https://github.com/Bush2021/chrome_plus) 的便携版 `.7z`，由本仓库工作流在版本更新时自动打包，仅随 Release 提供；`Size` / `SHA-256` 请以 Release 附件实际信息为准。

## 校验方法

点击表格 SHA-256 列展开完整哈希，下载后与本地计算结果比对。

<details>
<summary><strong>命令行校验（点击展开）</strong></summary>

### Windows x64

文件名：`x64_159.0.8154.113_chrome_installer_uncompressed.exe`

```text
4e16a0e8bc94b24c0218ddc69caf5cb1c053026f4d4249a242e65dc3e965137c
```

PowerShell（在文件所在目录执行）：

```powershell
Get-FileHash .\x64_159.0.8154.113_chrome_installer_uncompressed.exe -Algorithm SHA256
```

CMD（可选）：

```bat
certutil -hashfile x64_159.0.8154.113_chrome_installer_uncompressed.exe SHA256
```

### Windows ARM64

文件名：`arm64_159.0.8154.113_chrome_installer_uncompressed.exe`

```text
32d1b88b206344a779ed6f92032ed16ac9280516eca733bbc22467513c2531f7
```

PowerShell（在文件所在目录执行）：

```powershell
Get-FileHash .\arm64_159.0.8154.113_chrome_installer_uncompressed.exe -Algorithm SHA256
```

CMD（可选）：

```bat
certutil -hashfile arm64_159.0.8154.113_chrome_installer_uncompressed.exe SHA256
```

### macOS x64

文件名：`x64_GoogleChrome-159.0.8154.113.dmg`

```text
a4b3302405cf72a2b213a878506113bbcbf6b31785c1336622b12b97e8f6337c
```

macOS / Linux：

```bash
shasum -a 256 x64_GoogleChrome-159.0.8154.113.dmg
```

### Windows x64 (Chrome++)

文件名：`x64_159.0.8154.113_chrome.7z`（由工作流整合 [chrome_plus](https://github.com/Bush2021/chrome_plus) 自动生成，SHA-256 以 Release 附件实际下载结果为准）

PowerShell（在文件所在目录执行）：

```powershell
Get-FileHash .\x64_159.0.8154.113_chrome.7z -Algorithm SHA256
```

CMD（可选）：

```bat
certutil -hashfile x64_159.0.8154.113_chrome.7z SHA256
```

### Windows ARM64 (Chrome++)

文件名：`arm64_159.0.8154.113_chrome.7z`（由工作流整合 [chrome_plus](https://github.com/Bush2021/chrome_plus) 自动生成，SHA-256 以 Release 附件实际下载结果为准）

PowerShell（在文件所在目录执行）：

```powershell
Get-FileHash .\arm64_159.0.8154.113_chrome.7z -Algorithm SHA256
```

CMD（可选）：

```bat
certutil -hashfile arm64_159.0.8154.113_chrome.7z SHA256
```

</details>

## Notes

- 使用 7-Zip 解压并配合[chrome_plus](https://github.com/Bush2021/chrome_plus)以实现便携化使用。
- 每次版本更新时旧 Release 会被自动替换，仓库始终只保留一个 Release。
- `data.json` 保存了全部 13 个渠道/架构的原始响应（Stable / Beta / Dev / Canary × win x86/x64/arm64 / mac x64）
