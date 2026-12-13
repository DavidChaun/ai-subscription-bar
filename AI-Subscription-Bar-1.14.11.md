# AI Subscription Bar 1.14.11

- **额度面板新增模型价格表与 Token 等效折算**：在本地额度面板中展示 Codex 与 Antigravity 全部已收录模型的输入 / 缓存命中 / 缓存写入 / 输出单价（USD / 1M tokens），并支持选择任意目标模型（含 Codex 标准 1x / Fast 2x）将当前周期全部模型消耗按实际 Token 结构折算为目标模型等效 Token，在周额度周期下还可按已用比例推算整周 100% 可用量；「模型完整明细」同步新增模型单价与目标模型折算列。

支持 Apple Silicon（M 系列）Mac，macOS 15 或以上。若更新后遇到系统权限异常，可在终端运行 `tccutil reset All local.aisubscriptionbar` 后重新授权。
