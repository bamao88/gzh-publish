# gzh-publish · 微信公众号自动排版发布工具

把一篇 Markdown 文章自动排版成公众号样式 HTML，并通过微信公众号官方接口创建草稿（可选直接发布）。内置多套主题、多账号 profile、横版封面生成套件。

> 这是从内容工具链中独立拆分出来的「公众号发布」组件。只处理微信公众号，不涉及小红书 / 视频号等其他平台。

## 功能

- **Markdown → 公众号 HTML 排版**：代码高亮、微信兼容样式（内联化处理），多主题切换。
- **草稿 / 发布**：调用微信 `draft/add` 创建草稿，`--publish` 可直接群发。
- **多账号**：`~/.gzh-publish/config.json` 用 profiles 管理多个公众号，`--profile` 切换。
- **横版封面生成**：`cover-kit/` 内置封面套件，按标题/日期自动生成符合微信 `2.35:1` + `1:1` 双场景裁剪的封面长图。

## 安装

```bash
git clone <this-repo-url> gzh-publish
cd gzh-publish
npm install
```

需要 Node.js 18+。运行通过 `npx tsx`（已在 devDependencies 中）。

封面生成脚本是 Python，额外需要 Pillow：

```bash
pip install Pillow
```

## 配置凭证

需要微信公众号的 `AppID` 和 `AppSecret`（公众号后台 → 设置与开发 → 基本配置）。任选一种方式：

1. **配置文件（多账号，推荐）** — `~/.gzh-publish/config.json`：
   ```json
   {
     "profiles": {
       "mdx":    { "WECHAT_APP_ID": "wx...", "WECHAT_APP_SECRET": "..." },
       "wxp-ai": { "WECHAT_APP_ID": "wx...", "WECHAT_APP_SECRET": "..." }
     },
     "default": "mdx"
   }
   ```
   用 `--profile mdx` / `--profile wxp-ai` 切换；不加则用 `default`。
2. **环境变量** — `WECHAT_APP_ID` + `WECHAT_APP_SECRET`。
3. **本地 `.env`** — 在文章所在目录放 `.env`（见 `.env.example`）。

> ⚠️ 微信接口要求把服务器出口 IP 加入公众号 IP 白名单，否则取 token 会失败。

验证凭证：

```bash
npx tsx src/index.ts --check-auth
npx tsx src/index.ts --check-auth --profile mdx
```

## 使用

```bash
# 仅创建草稿（推荐）
npx tsx src/index.ts article.md --theme claude

# 预览 HTML，不上传
npx tsx src/index.ts article.md --theme claude --dry-run

# 指定账号
npx tsx src/index.ts article.md --profile wxp-ai --theme coral

# 创建草稿并直接发布
npx tsx src/index.ts article.md --theme claude --publish
```

### 命令行参数

| 参数 | 说明 |
|---|---|
| `--theme <id>` | 排版主题（默认 `medium`；frontmatter 里的 `theme` 优先级更高） |
| `--profile <name>` | 指定账号 profile（多账号时） |
| `--publish` | 创建草稿后直接发布（默认仅草稿） |
| `--dry-run` | 仅生成 HTML 预览，不调用微信接口 |
| `--check-auth` | 验证微信凭证 |

### 可用主题

| 主题 id | 风格 |
|---|---|
| `medium` | Medium 风格（默认） |
| `claude` | Claude / 直觉机器漫谈风格 |
| `coral` | 粉红 / 珊瑚系 |
| `openai` | OpenAI 风格，适合技术文章 |
| `cards-claude` | 卡片感 Claude |
| `monograph_all_both` | 黑白书页 / 专著感 |
| `minimal` | 零干扰极简 |

主题样式细节见 [`docs/theme-style-reference.md`](docs/theme-style-reference.md)。

## Markdown frontmatter

```yaml
---
title: "文章标题"
cover: cover.png          # 必填，相对 .md 的路径；没有封面无法上传草稿
theme: claude             # 可选，覆盖 --theme
author: 作者名            # 可选
digest: 文章摘要          # 可选，最多 120 字
published: false          # false=未发布 / draft=草稿 / true=已发布（true 会被跳过）
# 可选：手动指定封面裁剪（归一化坐标 X1_Y1_X2_Y2）
# pic_crop_235_1: 0_0_0.701481_1
# pic_crop_1_1: 0.701481_0_1_1
---
```

注意：

- 封面图是微信草稿的**必填项**。
- 正文开头与 `title` 同名的一级标题会自动作为公众号标题处理，不重复写进正文。
- 草稿创建后需在公众号后台手动发布，或用 `--publish` 直接群发。
- `published: true` 的文章会被跳过。

## 封面生成

`cover-kit/ai-pm-assistant/` 是「AI PM 小助理」号的横版封面套件（底图 + 字体 + `generate_cover.py`）。生成的封面是左右拼接长图：左侧供消息列表 `2.35:1` 场景，右侧供转发卡片 / 公众号主页 `1:1` 场景；上传草稿时工具会自动写入裁剪坐标。

```bash
# 普通文章封面（标题自动拆分上下两段 + 提取右侧关键词）
python3 cover-kit/ai-pm-assistant/generate_cover.py article \
  --title "文章标题" --output /absolute/path/cover.png

# 日报封面（只填日期）
python3 cover-kit/ai-pm-assistant/generate_cover.py daily \
  --date 5月26日 --output /absolute/path/daily-cover.png
```

字段规则、裁剪细节见 [`cover-kit/ai-pm-assistant/README.md`](cover-kit/ai-pm-assistant/README.md)。封面套件是特定账号品牌资产，复用到其它账号前请替换底图与字段。

## 目录结构

```
src/                       发布工具（TypeScript）
  index.ts                 CLI 入口
  typeset.ts / wechat.ts   排版 + 微信接口
  lib/themes/              主题样式
docs/                      主题样式参考
assets/default-cover.png   默认封面兜底图
cover-kit/ai-pm-assistant/ 横版封面生成套件（含字体）
```

## 字体授权

`cover-kit/ai-pm-assistant/fonts/` 内置字体：思源宋体 / 思源黑体（Adobe，SIL Open Font License 1.1）、阿里巴巴普惠体（免费商用）。详见 `fonts/README.md`。

## 安全约定

真实发布是对外动作。默认只创建草稿、不替你点最终发布；需要群发时显式加 `--publish`。多账号场景务必先 `--check-auth` 确认发到了正确的账号。
