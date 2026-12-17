# AI Subscription Bar 1.14.15

- **恢复本机 `google-colab-cli` 算力余额读取**：将 `colab-cli` 实际配置目录 `~/.config/colab-cli` 纳入本地凭据检测，未配置手动 Cookie 时优先以非交互隔离模式调用 `colab usage` 读取 Colab 算力单元（同时保留 `open` 阻断垫片与 300 秒失败冷却，不会弹出浏览器登录页）。

支持 Apple Silicon（M 系列）Mac，macOS 15 或以上。若更新后遇到系统权限异常，可在终端运行 `tccutil reset All local.aisubscriptionbar` 后重新授权。
