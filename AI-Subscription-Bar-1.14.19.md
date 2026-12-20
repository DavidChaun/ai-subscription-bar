# AI Subscription Bar 1.14.19

- **新增 Orchestrator 交接与缓存重算统计**：在用量面板的 Antigravity 页「模型完整明细」下方新增「Orchestrator 交接与缓存重算」表，按本机会话展示规划/执行模型与步数、缓存命中率、交接次数与重算开销、同角色缓存中途失效次数与重算开销，以及重算额外费用与占比（按当前时间段筛选）。
- **修复已关闭 Antigravity 历史会话读取为空的问题**：改用读写方式打开临时数据库副本，解决缺少 `-wal`/`-shm` 附属文件的 WAL 模式会话数据库查询失败且无报错的问题（不会修改原始文件）。更新后此前漏计的历史用量与费用会被补全，数字可能会明显增加。

支持 Apple Silicon（M 系列）Mac，macOS 15 或以上。若更新后遇到系统权限异常，可在终端运行 `tccutil reset All local.aisubscriptionbar` 后重新授权。
