# md2wechat-lite

> 微信公众号排版工具 —— **AI mode 精简版**（无需 API Key）

基于 [geekjourneyx/md2wechat-skill](https://github.com/geekjourneyx/md2wechat-skill) 改编，仅保留 **AI mode** 排版功能。

适用于：没有 md2wechat.cn API Key，但想用 **autumn-warm / spring-fresh / ocean-calm** 等设计主题排版公众号文章的场景。

---

## 📦 安装

```bash
# 已有 Go CLI（版本 v2.5.0）
md2wechat --version

# 已有 npm CLI（版本 v2.0.5）
/home/admin/.hermes/node/bin/md2wechat --version
```

## 🚀 快速使用

```bash
# 1. 获取 AI 设计提示词
source ~/.md2wechat/.env.your_account
md2wechat convert article.md --mode ai --theme autumn-warm --title "文章标题(≤32字)"

# 2. LLM 按提示词生成 HTML（纯内联样式，需先去 frontmatter）
# 3. 生成封面图 + 推送草稿
WECHAT_APP_ID="$WECHAT_APPID" WECHAT_APP_SECRET="$WECHAT_SECRET" \
  /home/admin/.hermes/node/bin/md2wechat sync-html /tmp/article.html \
    --title "短标题" --author "作者名" --cover /tmp/cover.png
```

## 🎨 AI mode 主题

| 主题 | 色调 | 适用场景 |
|------|------|---------|
| **autumn-warm** | 🟠 秋日暖光 | 温暖文艺、个人随笔 |
| **spring-fresh** | 🟢 春日清新 | 轻松话题 |
| **ocean-calm** | 🔵 深蓝静谧 | 科技/金融分析 |
| **custom** | 🎨 自定义 | 自由风格 |

**注意**：AI mode **不直接生成 HTML**，返回设计提示词（JSON），需要 LLM 处理后得到最终 HTML。

## 📋 与原版差异

[geekjourneyx/md2wechat-skill](https://github.com/geekjourneyx/md2wechat-skill) 有两个排版模式：

| 模式 | API Key | 主题数 |
|------|---------|--------|
| `--mode api` | ✅ 需要 md2wechat.cn key | 48 主题 + 43 布局模块 |
| `--mode ai` | ❌ 不需要 | 4 主题 |

**md2wechat-lite** 删除了 `--mode api` 相关所有内容，仅保留：

- ✅ **AI mode**：autumn-warm / spring-fresh / ocean-calm / custom
- ✅ **npm CLI**：纯 HTML 转换，手动粘贴
- ✅ **WeChat API 直调**：Python 直接上传草稿
- ✅ **中文文档**：全部改为中文
- ✅ **坑点速查**：frontmatter 渲染、编号冲突、微信兼容性等

## 🔧 多账号配置

```bash
# ~/.md2wechat/.env.jdqx
export WECHAT_APPID_JDQX="wxf..."
export WECHAT_SECRET_JDQX=***

# 使用
source ~/.md2wechat/.env.jdqx
```

## 📁 文件结构

```
md2wechat-lite/
├── README.md         # 本文件
├── SKILL.md          # Hermes Agent skill 定义
└── CHANGELOG.md      # 修改记录
```

## 📄 许可证

本仓库是对 [geekjourneyx/md2wechat-skill](https://github.com/geekjourneyx/md2wechat-skill)（MIT License）的改编衍生作品，保留原作者版权。

## 🔗 相关项目

- [geekjourneyx/md2wechat-skill](https://github.com/geekjourneyx/md2wechat-skill) — 原版（完整功能）
- [geekjourneyx/md2wechat](https://github.com/geekjourneyx/md2wechat) — md2wechat CLI 工具