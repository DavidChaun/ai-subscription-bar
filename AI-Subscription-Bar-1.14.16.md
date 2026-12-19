# AI Subscription Bar 1.14.16

- **新增 Gemini Helium（`gemini-4-helium`）支持**：添加模型识别与参考费率（输入 `$1.50` / 缓存命中 `$0.075` / 输出 `$7.50` per 1M tokens），额度面板价格表与 Token 折算器同步自动展示。
- **Orchestrator 独立统计**：将 `Orchestrator (Neon)` / `Orchestrator (Carbon)` 等单独拆分为 `orchestrator-neon` / `orchestrator-carbon` / `orchestrator`（不再混入 `gemini-4-neon` / `gemini-4-carbon`），完整统计每轮 Token 与输出速率，按规划模型单价做参考估价（档位标注为 `Orchestrator（按规划模型估价）`），并在额度面板中映射到 Gemini 周额度桶用于推算整周可用量。

支持 Apple Silicon（M 系列）Mac，macOS 15 或以上。若更新后遇到系统权限异常，可在终端运行 `tccutil reset All local.aisubscriptionbar` 后重新授权。
