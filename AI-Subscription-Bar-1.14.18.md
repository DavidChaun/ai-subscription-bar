# AI Subscription Bar 1.14.18

- **合并 Orchestrator 编排用量至对应底层模型**：修复 `Gemini Helium (Orchestrator)`（`gemini-flash-worker-agy`）被误按规划模型单价（2x）计费的问题；不再单独展示 `orchestrator` / `orchestrator-neon` 条目，直接将规划轮次与执行轮次分别归入 `gemini-4-neon`、`gemini-4-helium`、`gemini-4-carbon` 等真实模型并按各自单价准确计费，同时自动兼容归并此前缓存中的旧 `orchestrator*` 记录。

支持 Apple Silicon（M 系列）Mac，macOS 15 或以上。若更新后遇到系统权限异常，可在终端运行 `tccutil reset All local.aisubscriptionbar` 后重新授权。
