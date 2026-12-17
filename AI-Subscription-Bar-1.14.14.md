# AI Subscription Bar 1.14.14

- **修复 Antigravity 2.41+ 周额度与当前周费用消失的问题**：兼容本地 Language Server `RetrieveUserQuotaSummary` 接口新增的 `{"response":{"groups":[...]}}` 外层包裹结构，完整解析 Gemini 与 Claude 的 5 小时与每周剩余额度及重置时间，同步恢复费用估算中的「当前周额度」展示。

支持 Apple Silicon（M 系列）Mac，macOS 15 或以上。若更新后遇到系统权限异常，可在终端运行 `tccutil reset All local.aisubscriptionbar` 后重新授权。
