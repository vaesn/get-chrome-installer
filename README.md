# Google Chrome Offline Installers (Auto Update)

> Windows x64 / Windows ARM64 / macOS x64 — Stable 离线安装包，以及整合 [chrome_plus](https://github.com/Bush2021/chrome_plus) 的 Windows 便携版 `.7z`，定时同步 Google Update 服务并发布到本仓库 Release。

[打开最新 Release](https://github.com/vaesn/get-chrome-installer/releases/latest)

## Latest Stable

| Platform | Version | Size | Google Direct | GitHub Release Mirror | SHA-256 |
| -------- | ------- | ---- | ------------- | --------------------- | ------- |
| **Windows x64** | `159.0.8154.59` | 517.94 MB | [dl.google.com](https://dl.google.com/release2/chrome/adxbapj2uufys6l6umeblsgbn3fq_159.0.8154.59/159.0.8154.59_chrome_installer_uncompressed.exe) | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/x64_159.0.8154.59_chrome_installer_uncompressed.exe) | <details><summary><code>af10e9d69133d9c5…</code></summary><code>af10e9d69133d9c5c2bba2a5f12303eef5103dc5e538754c501e7a026711058f</code></details> |
| **Windows ARM64** | `159.0.8154.59` | 422.91 MB | [dl.google.com](https://dl.google.com/release2/chrome/amw3llaqrpzolwj2ohfx5oglly_159.0.8154.59/159.0.8154.59_chrome_installer_uncompressed.exe) | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/arm64_159.0.8154.59_chrome_installer_uncompressed.exe) | <details><summary><code>7fa9f53d09e75f5a…</code></summary><code>7fa9f53d09e75f5a8385767851bd314c63e540ff44c1db8698788011931a28db</code></details> |
| **macOS x64** | `159.0.8154.59` | 277.34 MB | [dl.google.com](https://dl.google.com/release2/chrome/acsnmcfjbwohrn4nfhkyvfjnlwza_159.0.8154.59/GoogleChrome-159.0.8154.59.dmg) | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/x64_GoogleChrome-159.0.8154.59.dmg) | <details><summary><code>083b0fd33525dcbc…</code></summary><code>083b0fd33525dcbc5a695da315cbe83586798da6e80779547dc7a2a601da864a</code></details> |
| **Windows x64 (Chrome++)** | `159.0.8154.59` | N/A | — | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/x64_159.0.8154.59_chrome.7z) | N/A |
| **Windows ARM64 (Chrome++)** | `159.0.8154.59` | N/A | — | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/arm64_159.0.8154.59_chrome.7z) | N/A |

> 带 **(Chrome++)** 后缀的行为整合 [chrome_plus](https://github.com/Bush2021/chrome_plus) 的便携版 `.7z`，由本仓库工作流在版本更新时自动打包，仅随 Release 提供；`Size` / `SHA-256` 请以 Release 附件实际信息为准。

## 校验方法

点击表格 SHA-256 列展开完整哈希，下载后与本地计算结果比对。

<details>
<summary><strong>命令行校验（点击展开）</strong></summary>

### Windows x64

文件名：`x64_159.0.8154.59_chrome_installer_uncompressed.exe`

```text
af10e9d69133d9c5c2bba2a5f12303eef5103dc5e538754c501e7a026711058f
```

PowerShell（在文件所在目录执行）：

```powershell
Get-FileHash .\x64_159.0.8154.59_chrome_installer_uncompressed.exe -Algorithm SHA256
```

CMD（可选）：

```bat
certutil -hashfile x64_159.0.8154.59_chrome_installer_uncompressed.exe SHA256
```

### Windows ARM64

文件名：`arm64_159.0.8154.59_chrome_installer_uncompressed.exe`

```text
7fa9f53d09e75f5a8385767851bd314c63e540ff44c1db8698788011931a28db
```

PowerShell（在文件所在目录执行）：

```powershell
Get-FileHash .\arm64_159.0.8154.59_chrome_installer_uncompressed.exe -Algorithm SHA256
```

CMD（可选）：

```bat
certutil -hashfile arm64_159.0.8154.59_chrome_installer_uncompressed.exe SHA256
```

### macOS x64

文件名：`x64_GoogleChrome-159.0.8154.59.dmg`

```text
083b0fd33525dcbc5a695da315cbe83586798da6e80779547dc7a2a601da864a
```

macOS / Linux：

```bash
shasum -a 256 x64_GoogleChrome-159.0.8154.59.dmg
```

### Windows x64 (Chrome++)

文件名：`x64_159.0.8154.59_chrome.7z`（由工作流整合 [chrome_plus](https://github.com/Bush2021/chrome_plus) 自动生成，SHA-256 以 Release 附件实际下载结果为准）

PowerShell（在文件所在目录执行）：

```powershell
Get-FileHash .\x64_159.0.8154.59_chrome.7z -Algorithm SHA256
```

CMD（可选）：

```bat
certutil -hashfile x64_159.0.8154.59_chrome.7z SHA256
```

### Windows ARM64 (Chrome++)

文件名：`arm64_159.0.8154.59_chrome.7z`（由工作流整合 [chrome_plus](https://github.com/Bush2021/chrome_plus) 自动生成，SHA-256 以 Release 附件实际下载结果为准）

PowerShell（在文件所在目录执行）：

```powershell
Get-FileHash .\arm64_159.0.8154.59_chrome.7z -Algorithm SHA256
```

CMD（可选）：

```bat
certutil -hashfile arm64_159.0.8154.59_chrome.7z SHA256
```

</details>

## Notes

- 使用 7-Zip 解压并配合[chrome_plus](https://github.com/Bush2021/chrome_plus)以实现便携化使用。
- Tag 固定为 `latest`，每次版本更新时旧 Release 会被自动替换，仓库始终只保留一个 Release。
- `data.json` 保存了全部 13 个渠道/架构的原始响应（Stable / Beta / Dev / Canary × win x86/x64/arm64 / mac x64）
