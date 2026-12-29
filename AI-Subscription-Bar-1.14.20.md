# AI Subscription Bar 1.14.20

- **合并 T3 Code 与所有隔离 Antigravity 实例的用量统计**：每次读取时动态扫描 `~/.gemini/antigravity*/conversations`（涵盖 App、CLI、IDE、ACP 及多 profile 目录）以及 `~/.t3/userdata/providers/antigravity/<实例ID>/[子目录/]conversations`（如 `antigravity-acp`），新增账号或实例无需重启应用即可自动并入总用量与费用（继续按 `fileTag:responseID` 去重）。

支持 Apple Silicon（M 系列）Mac，macOS 15 或以上。若更新后遇到系统权限异常，可在终端运行 `tccutil reset All local.aisubscriptionbar` 后重新授权。
