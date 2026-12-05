# 变更记录

## 未发布

### Added

- 初始化仓库：`src/index.html` 一局 2048（4×4，2/4 按 9:1 生成，同数相合、分数累加、合到 2048 提示继续）
- 操作：方向键、WASD、棋盘滑动；撤销只留一步，用来救手滑
- 最高分存 localStorage（键 `qtgame-merge-best`），重开不清
- 发布链路：push main → OSS 桶 `qtgame-merge-site` → CDN `merge.game.quanttide.com`，全站 no-cache
