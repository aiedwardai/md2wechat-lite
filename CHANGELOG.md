# Changelog

## 2026-06-21 — v2.1.0-lite

基于 [geekjourneyx/md2wechat-skill](https://github.com/geekjourneyx/md2wechat-skill) v2.1.0 改编。

### 新增
- 中文文档：全部内容改为中文
- 坑点速查表：frontmatter 渲染、md2wechat 编号前缀、微信兼容性
- AI mode 主题展示：autumn-warm / spring-fresh / ocean-calm / custom
- WeChat API 直调 Python 示例（备用方案）

### 删除
- `--mode api` 相关：48 主题、43 布局模块、`--draft` 推稿
- `MD2WECHAT_API_KEY` 相关文档
- 英文描述，统一改为中文
- Intent Routing / Brand Profile Per Account 等原版高级功能

### 修改
- 重命名 `md2wechat` → `md2wechat-lite`
- SKILL.md 缩减至 5,450 字符（原版约 14,000 字符）
- 发布流程改为纯 AI mode 路径

### 保留
- Go CLI v2.5.0 AI mode 调用方式
- npm CLI v2.0.5 `sync-html` 草稿推送
- WeChat API 直调（`draft/add`、`material/add_material`）
- 多账号 env 文件切换方案