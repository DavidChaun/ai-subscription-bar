# AI Subscription Bar 1.14.12

- **彻底修复后台轮询额度时反复弹出浏览器登录页的问题**：调整 Antigravity 与 Colab 额度读取顺序，优先走本地 Language Server 与纯 HTTP / Chrome Cookie 接口；仅在检测到本地已存在有效 OAuth / CLI 凭据且未处于失败冷却期（300 秒）时才回退调用 `agy` / `colab` CLI，并为子进程注入非交互环境与 `open` 阻断垫片，避免未登录或登录态过期时不断拉起 `accounts.google.com` 标签页。

支持 Apple Silicon（M 系列）Mac，macOS 15 或以上。若更新后遇到系统权限异常，可在终端运行 `tccutil reset All local.aisubscriptionbar` 后重新授权。
