# AI Subscription Bar 1.14.10

- **过滤无效占位重置时间**：修复 `parseISO8601Timestamp` 与卡片渲染未过滤 `1970-01-01T00:00:00Z`（epoch 0）的问题，未开始消耗的 Claude 额度不再误显示为 `1/1 08:00 重置`。
- **补齐环形卡片与 Flow 重置倒计时**：为 Antigravity 下的 Claude 环形卡片与 Google Flow 月度重置卡片同步补充相对时间（如 `2天后`、`4小时后`）。

支持 Apple Silicon（M 系列）Mac，macOS 15 或以上。若更新后遇到系统权限异常，可在终端运行 `tccutil reset All local.aisubscriptionbar` 后重新授权。
