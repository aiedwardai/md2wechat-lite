---
name: md2wechat-lite
description: Convert Markdown to WeChat Official Account HTML — AI mode only（无需API Key）。使用 Go CLI (v2.5.0) AI mode 生成设计提示词，LLM处理生成HTML，npm CLI推送草稿。
version: 2.1.0-lite
aliases: [md2wechat-lite, md2wx-lite]
source: https://github.com/geekjourneyx/md2wechat-skill (Lite改编版)
author: geekjourneyx
tags: [wechat, markdown, publishing, article, ai-mode]
---

# md2wechat-lite — WeChat 公众号排版（AI mode 精简版）

使用 `md2wechat` Go CLI 的 **AI mode** 排版，无需 API Key。仅保留 AI mode（4 主题）和 npm CLI 草稿推送。

## 已安装工具

| 工具 | 版本 | 路径 |
|------|------|------|
| `md2wechat` (Go CLI) | **v2.5.0** | `/home/admin/.local/bin/md2wechat` |
| `md2wechat` (npm) | v2.0.5 | `/home/admin/.hermes/node/bin/md2wechat` |

## 可用排版模式（仅 AI mode）

| 主题 | 色调 | 适用场景 |
|------|------|---------|
| **autumn-warm** | 🟠 秋日暖光 | 温暖文艺、个人随笔 |
| **spring-fresh** | 🟢 春日清新 | 轻松话题 |
| **ocean-calm** | 🔵 深蓝静谧 | 科技/金融分析 |
| **custom** | 🎨 自定义 | 自由风格 |

**重要**: AI mode **不直接生成 HTML**，返回设计提示词（`action_required`），LLM处理后才能得最终 HTML。`--draft` 无效。

## 多账号配置

环境文件统一放在 `~/.md2wechat/.env.{abbr}`，格式为 `export`：

```bash
# ~/.md2wechat/.env.jdqx  (chmod 600)
export WECHAT_APPID_JDQX="wxf..."
export WECHAT_SECRET_JDQX="xxx"

# 发布时：
source ~/.md2wechat/.env.jdqx
```

## AI mode 发布完整流程

```bash
# Step 1: 获取 AI 设计提示词
source ~/.md2wechat/.env.daishou
WECHAT_APPID="$WECHAT_APPID_DAISHOU" WECHAT_SECRET="$WECHAT_SECRET_DAISHOU" \
  md2wechat convert article.md --mode ai --theme autumn-warm --title "短标题(≤32字)"

# Step 2: LLM 按提示词生成 HTML（纯内联样式，去 frontmatter）
# Step 3: Pillow 生成封面图
python3 -c "
from PIL import Image, ImageDraw, ImageFont
img = Image.new('RGB', (900, 383), '#1a1a2e')
draw = ImageDraw.Draw(img)
font = ImageFont.truetype('/usr/share/fonts/truetype/wqy/wqy-zenhei.ttc', 56)
draw.text((60, 60), '标题', fill='#ffffff', font=font)
img.save('/tmp/cover.png')
"

# Step 4: npm CLI 推送草稿
WECHAT_APP_ID="$WECHAT_APPID_DAISHOU" WECHAT_APP_SECRET="$WECHAT_SECRET_DAISHOU" \
  /home/admin/.hermes/node/bin/md2wechat sync-html /tmp/article.html \
    --title "短标题(≤32字)" --author "戴剑" --cover /tmp/cover.png
```

## 基础工作流

```bash
# Go CLI — AI mode（返回设计提示词，Agent处理后得HTML）
WECHAT_APPID="wx_xxx" WECHAT_SECRET=*** md2wechat convert article.md --mode ai --theme ocean-calm

# npm CLI — 纯HTML转换
/home/admin/.hermes/node/bin/md2wechat convert article.md output.html

# 预览 + 检查
md2wechat preview article.md
md2wechat inspect article.md --json
```

## 发布工作流

1. `md2wechat inspect` — 检查就绪
2. `md2wechat preview` — 本地预览
3. 转换为 HTML（选一种）：
   - **AI mode**: 返回设计提示词 → LLM生成HTML
   - **npm CLI**: 简单HTML输出，手动粘贴
4. 推草稿 → 后台手动发布

## 常见问题

- **THEME_MODE_MISMATCH**: API 主题（nyt-classic等）不能在 AI mode 使用。AI mode 只有 4 个主题。
- **TITLE_EXCEEDS_32**: `--title` 限制 32 字符（中文字符算3字节）。
- **40125 invalid appsecret**: `.env` 文件可能已过期，用 `~/.md2wechat.yaml` 的凭据。
- **48001 api unauthorized**: 个人订阅号不能自动发布，需后台手动点"发布"。
- **40007 invalid media_id**: 个人号不支持 `draft/update`，用 `draft/add` 创建新草稿。

## 坑点速查

| 坑点 | 解决方法 |
|------|---------|
| Markdown frontmatter 被渲染 | 生成 HTML 前先去 frontmatter |
| md2wechat 自动加章节编号 | 用 AI mode 获取提示词，手动生成干净 HTML |
| 微信不支持 Markdown | content 字段必须是 HTML |
| 微信重置 p 标签颜色 | 每个 `<p>` 加 `color: #4a413d` |
| 微信丢弃 body 样式 | 用 `<div>` 主容器包裹所有内容 |

## WeChat API 直调（AI mode 备用）

Python 直接调微信 API 上传草稿（比 npm CLI 更可控）：

```python
import json, urllib.request

# 获取 token
token_url = f'https://api.weixin.qq.com/cgi-bin/token?grant_type=client_credential&appid={appid}&secret={secret}'
access_token = json.loads(urllib.request.urlopen(token_url).read())['access_token']

# 上传封面
upload_url = f'https://api.weixin.qq.com/cgi-bin/material/add_material?access_token={access_token}&type=image'
# multipart POST 上传 cover.png → 得到 cover_media_id

# 创建草稿（content 必须是 HTML）
articles = [{
    "title": "标题",
    "author": "戴剑",
    "digest": "摘要",
    "content": html_content,  # 完整HTML，含内联样式
    "thumb_media_id": cover_media_id,
    "need_open_comment": 0,
}]
draft = json.loads(urllib.request.urlopen(
    urllib.request.Request(
        f'https://api.weixin.qq.com/cgi-bin/draft/add?access_token={access_token}',
        data=json.dumps({"articles": articles}, ensure_ascii=False).encode('utf-8'),
        method='POST'
    )
).read())
# → media_id
```

## 关联文件

- `~/.md2wechat/.env.{abbr}` — 各公众号凭据
- `~/.md2wechat/styles.yaml` — 风格/颜色配置
- `~/.md2wechat/styles/` — 剑闻/剑识/洞剑/智剑 风格文件