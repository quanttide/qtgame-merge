# 变更记录

## 未发布

- 站点下线：merge.game.quanttide.com 与 2048.game.quanttide.com 已在 CDN 删除，桶 qtgame-merge-site 已删

## 未发布

### Removed

- 量潮 2048 分离为独立仓 `qtgame-2048`：`src/index.html` 与发布链路随迁，站点迁至 2048.game.quanttide.com，本仓退为合并类游戏合集仓；`merge.game.quanttide.com` 指向同一站点，继续可用

## 2026-12-05 初始化（未发布）

### Added

- 初始化仓库：`src/index.html` 一局 2048（4×4，2/4 按 9:1 生成，同数相合、分数累加、合到 2048 提示继续）
- 操作：方向键、WASD、棋盘滑动；撤销只留一步，用来救手滑
- 最高分存 localStorage（键 `qtgame-merge-best`），重开不清
- 发布链路：push main → OSS 桶 `qtgame-merge-site` → CDN `merge.game.quanttide.com`，全站 no-cache
