# reveal-md-deploy

一个 Claude Code skill：把 Markdown 文件一键转成 reveal.js 网页幻灯片，自动部署到 GitHub Pages。

## 做了什么

```
你的 .md 文件 → reveal-md 构建 → 静态站 → git push → GitHub Pages 上线
```

全程一条命令触发，不需要你准备模板、配置构建、手动部署。

## 依赖

- Node.js / npm
- [reveal-md](https://github.com/webpro/reveal-md)（自动安装）
- Git（需要配置 user.name / user.email）
- GitHub CLI `gh` 或 `GITHUB_TOKEN`

## 安装

把 `.skill` 文件拖入 Claude Code 即可。或者解压到 `~/.claude/skills/reveal-md-deploy/`。

## 使用

对 Claude Code 说类似的话：

> "帮我把 ~/Documents/分享/生涯宣讲.md 转成幻灯片部署上线"

Skill 会引导你提供：
- Markdown 文件路径
- 项目存放目录
- GitHub 仓库名（可选，影响 Pages URL）

## 模板

基于 [TonyCrane/slide-template](https://github.com/TonyCrane/slide-template) 的主题，包含：
- JetBrains Mono + 霞鹜文楷字体
- 三线表、多列布局
- 学术风 H2 蓝色下划线
- 幻灯片圆角边框

## Markdown 写法

用 `<!--s-->` 分隔水平翻页（→ 键），`<!--v-->` 分隔垂直翻页（↓ 键）：

```markdown
# 第一页
内容...
<!--s-->
# 第二页
<!--v-->
## 第二页的子页
```

## 许可

MIT
