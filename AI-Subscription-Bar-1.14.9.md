# AI Subscription Bar 1.14.9

- **修复 Gemini 网页额度查询接口**：更新 `UsagePageQuery` 查询签名与 `includeUsageLimits` 参数，新增从 `gemini.google.com/usage` 自动发现最新签名的兜底机制，并合并多段增量 Relay 响应与兼容 `percentageUsed` 零值省略。
- **重置时间新增倒计时显示**：在下拉菜单额度卡片与实时额度面板的重置时间后补充相对时间（如 `· 2天后`、`· 4小时后`、`· 30分钟后`）。

支持 Apple Silicon（M 系列）Mac，macOS 15 或以上。若更新后遇到系统权限异常，可在终端运行 `tccutil reset All local.aisubscriptionbar` 后重新授权。
