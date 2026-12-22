# LotusReleases

**LotusMaze** 官方客户端安装包公开分发仓库（不托管业务源码，所有构建产物通过 [GitHub Releases](https://github.com/LotusMaze-Lab/LotusReleases/releases) 分发）。

- **官方网站**：[https://sweetloser.com](https://sweetloser.com)
- **最新版下载页**：[前往 GitHub Releases 下载最新版 ↗](https://github.com/LotusMaze-Lab/LotusReleases/releases/latest)

---

## LotusCode（桌面编程智能体）下载指南

| 平台与架构 | 推荐安装包 | 绿色免安装归档 | 适用系统 |
| :--- | :--- | :--- | :--- |
| **macOS (Apple Silicon)** | `LotusCode-<version>-mac-arm64.dmg` | `LotusCode-<version>-mac-arm64.zip` | macOS 13+（M1 / M2 / M3 / M4 芯片） |
| **Windows (64-bit)** | `LotusCode-Setup-<version>-win-x64.exe` | `LotusCode-<version>-win-x64.zip` | Windows 11 x64（建议安装 PowerShell 7+） |

### 首次安装提示

- **macOS**：将 `LotusCode.app` 拖入 `Applications`（应用程序）目录。若未签名内部测试包首次打开提示“无法验证开发者”，可在终端执行一次：
  ```bash
  xattr -cr /Applications/LotusCode.app
  ```
- **Windows**：运行 `LotusCode-Setup-*-win-x64.exe` 可自定义安装路径并自动创建桌面快捷方式；若出现 Windows SmartScreen 提示，点击 **「更多信息」→「仍要运行」** 即可。所有安装包均可在对应 Release 页面核对 `SHA256SUMS.txt` 校验值。
