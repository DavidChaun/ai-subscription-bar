# AI Subscription Bar 1.14.13

- **适配 Antigravity 2.41+ 本地 Daemon 发现机制**：优先读取 `~/.gemini/antigravity/daemon/*.json` 中的 `httpsPort` / `httpPort` 与 `csrfToken`（并校验进程存活状态）直连本地 Language Server 获取额度，兼容新版不再通过命令行 `--csrf_token` 传参的改动，同时保留旧版 `ps`/`lsof` 发现回退。
- **修复 Google Colab 接口返回 HTTP 400**：为 `/tun/m/ccu-info` 请求补齐必需的 `X-Colab-Tunnel: Google` 与 `Origin` 请求头，恢复通过本机 Chrome Cookie 或 OAuth 正常读取 Colab 算力单元余额。

支持 Apple Silicon（M 系列）Mac，macOS 15 或以上。若更新后遇到系统权限异常，可在终端运行 `tccutil reset All local.aisubscriptionbar` 后重新授权。
