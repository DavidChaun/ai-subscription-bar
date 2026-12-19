# AI Subscription Bar 1.14.17

- **修复 Antigravity 同步缓存与 iCloud 历史记录的模型名归一化**：升级版本新增模型（如 `Gemini Helium`）或拆分 `Orchestrator` 后，旧缓存/多端记录在合并与读取时会统一经过 `AntigravityPricing.normalizeModel` 归一化，并自动自愈此前的 `未确认模型` 与 `未收录费率` 冲突（含兼容旧版 `gemini-4-neon` / `gemini-4-carbon` 与新版 `orchestrator-neon` / `orchestrator-carbon` 归并），不再出现 `$0.00` 重复条目。

支持 Apple Silicon（M 系列）Mac，macOS 15 或以上。若更新后遇到系统权限异常，可在终端运行 `tccutil reset All local.aisubscriptionbar` 后重新授权。
