# Google Chrome Offline Installers (Auto Update)

> Windows x64 / Windows ARM64 / macOS x64 — Stable 离线安装包，以及整合 [chrome_plus](https://github.com/Bush2021/chrome_plus) 的 Windows 便携版 `.7z`，定时同步 Google Update 服务并发布到本仓库 Release。

[打开最新 Release](https://github.com/vaesn/get-chrome-installer/releases/latest)

## Latest Stable

| Platform | Version | Size | Google Direct | GitHub Release Mirror | SHA-256 |
| -------- | ------- | ---- | ------------- | --------------------- | ------- |
| **Windows x64** | `158.0.8127.108` | 512.97 MB | [dl.google.com](https://dl.google.com/release2/chrome/ix64egnrqwfhwh52e73wysmu5i_158.0.8127.108/158.0.8127.108_chrome_installer_uncompressed.exe) | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/x64_158.0.8127.108_chrome_installer_uncompressed.exe) | <details><summary><code>40f774f330cd4a5b…</code></summary><code>40f774f330cd4a5bb80bfb503219cecb3181016920d806da180786f44f9e7dfe</code></details> |
| **Windows ARM64** | `158.0.8127.108` | 441.11 MB | [dl.google.com](https://dl.google.com/release2/chrome/hhrhvnmgrvjxlyu4w3gwqsjdga_158.0.8127.108/158.0.8127.108_chrome_installer_uncompressed.exe) | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/arm64_158.0.8127.108_chrome_installer_uncompressed.exe) | <details><summary><code>2372aea2544d526f…</code></summary><code>2372aea2544d526f1830aa9a40f22f04c76f30979e8ba8ec5cbf78abacf05024</code></details> |
| **macOS x64** | `158.0.8127.108` | 275.88 MB | [dl.google.com](https://dl.google.com/release2/chrome/hgdum6wvjrbdpjcppwtitxcori_158.0.8127.108/GoogleChrome-158.0.8127.108.dmg) | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/x64_GoogleChrome-158.0.8127.108.dmg) | <details><summary><code>425f7b5d01b23b1a…</code></summary><code>425f7b5d01b23b1a4463e0b573933c18863f82983f4e9804e31a7c35ac568bb8</code></details> |
| **Windows x64 (Chrome++)** | `158.0.8127.108` | N/A | — | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/x64_158.0.8127.108_chrome.7z) | N/A |
| **Windows ARM64 (Chrome++)** | `158.0.8127.108` | N/A | — | [GitHub Release](https://v4.gh-proxy.org/https://github.com/vaesn/get-chrome-installer/releases/latest/download/arm64_158.0.8127.108_chrome.7z) | N/A |

> 带 **(Chrome++)** 后缀的行为整合 [chrome_plus](https://github.com/Bush2021/chrome_plus) 的便携版 `.7z`，由本仓库工作流在版本更新时自动打包，仅随 Release 提供；`Size` / `SHA-256` 请以 Release 附件实际信息为准。

## 校验方法

点击表格 SHA-256 列展开完整哈希，下载后与本地计算结果比对。

<details>
<summary><strong>命令行校验（点击展开）</strong></summary>

### Windows x64

文件名：`x64_158.0.8127.108_chrome_installer_uncompressed.exe`

```text
40f774f330cd4a5bb80bfb503219cecb3181016920d806da180786f44f9e7dfe
```

PowerShell（在文件所在目录执行）：

```powershell
Get-FileHash .\x64_158.0.8127.108_chrome_installer_uncompressed.exe -Algorithm SHA256
```

CMD（可选）：

```bat
certutil -hashfile x64_158.0.8127.108_chrome_installer_uncompressed.exe SHA256
```

### Windows ARM64

文件名：`arm64_158.0.8127.108_chrome_installer_uncompressed.exe`

```text
2372aea2544d526f1830aa9a40f22f04c76f30979e8ba8ec5cbf78abacf05024
```

PowerShell（在文件所在目录执行）：

```powershell
Get-FileHash .\arm64_158.0.8127.108_chrome_installer_uncompressed.exe -Algorithm SHA256
```

CMD（可选）：

```bat
certutil -hashfile arm64_158.0.8127.108_chrome_installer_uncompressed.exe SHA256
```

### macOS x64

文件名：`x64_GoogleChrome-158.0.8127.108.dmg`

```text
425f7b5d01b23b1a4463e0b573933c18863f82983f4e9804e31a7c35ac568bb8
```

macOS / Linux：

```bash
shasum -a 256 x64_GoogleChrome-158.0.8127.108.dmg
```

### Windows x64 (Chrome++)

文件名：`x64_158.0.8127.108_chrome.7z`（由工作流整合 [chrome_plus](https://github.com/Bush2021/chrome_plus) 自动生成，SHA-256 以 Release 附件实际下载结果为准）

PowerShell（在文件所在目录执行）：

```powershell
Get-FileHash .\x64_158.0.8127.108_chrome.7z -Algorithm SHA256
```

CMD（可选）：

```bat
certutil -hashfile x64_158.0.8127.108_chrome.7z SHA256
```

### Windows ARM64 (Chrome++)

文件名：`arm64_158.0.8127.108_chrome.7z`（由工作流整合 [chrome_plus](https://github.com/Bush2021/chrome_plus) 自动生成，SHA-256 以 Release 附件实际下载结果为准）

PowerShell（在文件所在目录执行）：

```powershell
Get-FileHash .\arm64_158.0.8127.108_chrome.7z -Algorithm SHA256
```

CMD（可选）：

```bat
certutil -hashfile arm64_158.0.8127.108_chrome.7z SHA256
```

</details>

## Notes

- 使用 7-Zip 解压并配合[chrome_plus](https://github.com/Bush2021/chrome_plus)以实现便携化使用。
- Tag 固定为 `latest`，每次版本更新时旧 Release 会被自动替换，仓库始终只保留一个 Release。
- `data.json` 保存了全部 13 个渠道/架构的原始响应（Stable / Beta / Dev / Canary × win x86/x64/arm64 / mac x64）
