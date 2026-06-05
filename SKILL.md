---
name: reveal-md-deploy
description: "Turn a Markdown file into web slides and deploy to GitHub Pages with a shareable URL. Use when the user has an existing .md document and wants it published as online slides — the full pipeline from markdown to live site. Covers reveal-md build, TonyCrane slide template, and automatic GitHub Pages deployment. Trigger on: converting/publishing/deploying markdown to slides, 把md转成slide并部署上线, making a presentation from markdown and putting it online."
---

# reveal-md-deploy

Convert a Markdown file into a static reveal.js slide site and deploy to GitHub Pages — all in one flow.

## Prerequisites

Before starting, verify the environment. Stop and ask the user to resolve any missing piece.

### 1. Node.js and npm

```bash
node --version && npm --version
```

If missing, tell the user: "需要安装 Node.js。去 https://nodejs.org 下载安装，装完回来继续。"

### 2. reveal-md

```bash
reveal-md --version
```

If missing, install it (ask before installing globally):
```bash
npm install -g reveal-md
```

Explain: "reveal-md 是一个把 Markdown 渲染成 reveal.js 幻灯片的工具，需要全局安装一次。"

### 3. Git

```bash
git --version
```

Check `user.name` and `user.email` are configured:
```bash
git config --global user.name && git config --global user.email
```

If not set, guide the user:
```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### 4. GitHub authentication

Try in order, stop at the first one that works:

```bash
gh auth status
```

If `gh` is not installed, check for `$GITHUB_TOKEN`:
```bash
echo $GITHUB_TOKEN
```

If neither is available, tell the user:
"部署到 GitHub Pages 需要 GitHub 认证。你可以二选一：
- 安装 GitHub CLI：`brew install gh`（macOS），然后 `gh auth login`
- 或者设置 personal access token：`export GITHUB_TOKEN=ghp_xxx`

搞定后告诉我。"

Then re-check before continuing.

## Step 1: Gather information

Ask the user these three questions. **Ask all at once**, don't ask one by one.

1. **Markdown 文件路径** — 用户的 `.md` 文件在哪里？（绝对路径或相对路径）
2. **项目目录** — 想把 slide 项目生成到哪个文件夹？（例如 `~/slides/my-talk`）
3. **GitHub 仓库名**（可选）— 仓库名会影响 Pages 地址 `https://<user>.github.io/<repo>/`。如果不给，从项目目录名推断。

Also ask these optional questions if the user hasn't mentioned:
- **公开还是私有仓库？** 默认公开（GitHub Pages 免费版需要公开仓库）
- **自定义域名？** 如果有，记下来，部署完需要额外配置

Wait for the user's answers before proceeding.

## Step 2: Validate inputs

Check the Markdown file exists:
```bash
ls <markdown-file-path>
```
If not found, tell the user and ask for the correct path.

### Check for slide separators

reveal-md splits the Markdown into individual slides using separator markers. Check what separators are expected:

First, peek at the user's Markdown frontmatter to see if custom separators are defined:
```bash
grep -E "separator:|verticalSeparator:" <markdown-file-path>
```

If the file has custom separators (e.g., `separator: ^---$`), use those for the check below. Otherwise use the defaults: `<!--s-->` (horizontal) and `<!--v-->` (vertical).

Now check if these separators actually appear in the file body (not in the frontmatter):
```bash
grep -c "SEPARATOR" <markdown-file-path>
```

**If neither separator is found** in the file body, stop and tell the user:

"⚠️ 你的 Markdown 文件里没有找到幻灯片分页标记。reveal.js 会把整个文件当作一页幻灯片，可能不是你想要的。

请在 Markdown 里加上分页标记：
- `<!--s-->` 放在两页幻灯片之间（水平翻页，按 → 键）
- `<!--v-->` 放在一页幻灯片的子页面之间（垂直翻页，按 ↓ 键）

例如：
```
# 第一页
内容...
<!--s-->
# 第二页
内容...
<!--v-->
## 第二页的子页
内容...
```

改好之后告诉我，我继续。"

Wait for the user to confirm before proceeding. If the user insists on continuing without separators (single-page slide), proceed.

**If separators ARE found**, continue to the next step.

If the project directory already exists and is non-empty, ask:
"这个目录已经存在且有内容，是否清空覆盖？"

If the user says no, ask for a different directory.

## Step 3: Set up the project directory

Create the directory (and parents if needed):
```bash
mkdir -p <project-dir>
```

Copy the template files from this skill's assets into the project directory:

- `assets/template.html` → `<project-dir>/template.html`
- `assets/custom.css` → `<project-dir>/custom.css`

These are from TonyCrane's slide-template: a reveal-md Mustache template and a clean academic-style CSS theme (JetBrains Mono + LXGW WenKai Screen fonts, three-line tables, bordered slides, etc.).

## Step 4: Handle the Markdown file

**Copy** the user's `.md` file into the project directory. Never modify the user's original file.

Check if the Markdown has YAML frontmatter (starts with `---` on the first line):

```bash
head -1 <copied-md-file>
```

### If frontmatter IS present

Use the file as-is. Do not modify it. Make sure it at least includes `css: custom.css` in the frontmatter so the template CSS is loaded. If `css` is missing, add it:
```yaml
css: custom.css
```

### If frontmatter is NOT present

Prepend this default frontmatter to the copied file:

```yaml
---
title: <infer from filename or first heading>
separator: <!--s-->
verticalSeparator: <!--v-->
theme: simple
highlightTheme: github
css: custom.css
revealOptions:
    transition: 'slide'
    transitionSpeed: fast
    center: false
    slideNumber: "c/t"
    width: 1000
---
```

Infer the `title` from:
1. The Markdown filename (without `.md` extension)
2. Or the first `#` heading in the file
3. Fall back to "Presentation"

**Important:** Track whether frontmatter was injected. We'll delete the copied file after building.

## Step 5: Build the static site

Run reveal-md from inside the project directory:

```bash
cd <project-dir> && reveal-md <copied-md-filename> --static . --assets-dir assets --template template.html
```

This generates:
- `index.html` — the main slide page
- `dist/` — reveal.js core library
- `plugin/` — reveal.js plugins (markdown, highlight, math, notes, zoom, search)
- `css/highlight/` — code highlight theme
- `assets/` — custom.css and any other user assets

### Troubleshooting build failures

If the build fails:
- Check if the Markdown has malformed frontmatter (YAML syntax errors)
- Check if `reveal-md` version is up to date: `npm update -g reveal-md`
- If the error mentions template, verify `template.html` is in the project directory

## Step 6: Clean up the copied Markdown file

Delete the copied `.md` file from the project directory (it was only needed for building):
```bash
rm <project-dir>/<copied-md-filename>
```

Also remove `main.html` if it was generated (reveal-md sometimes generates both):
```bash
rm -f <project-dir>/main.html
```

The project directory should now contain only:
- `index.html`
- `dist/`, `plugin/`, `css/`, `assets/`
- `template.html`, `custom.css`

## Step 7: Push to GitHub

### 7a. Create GitHub repository

```bash
cd <project-dir>
git init
git add .
git commit -m "Deploy slide"
```

If using `gh` CLI:
```bash
gh repo create <repo-name> --public --source . --push
```

If using `GITHUB_TOKEN`:
```bash
# Create the repo via API
curl -s -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/user/repos \
  -d "{\"name\":\"<repo-name>\",\"private\":false}"

# Add remote and push
git remote add origin https://<token>@github.com/<user>/<repo-name>.git
git branch -M main
git push -u origin main
```

To find the GitHub username:
```bash
gh api user --jq '.login'    # if using gh
# or
curl -s -H "Authorization: token $GITHUB_TOKEN" https://api.github.com/user | grep '"login"'   # if using token
```

If the repo name is taken, ask the user for a different name.

### 7b. Enable GitHub Pages

Using `gh` CLI:
```bash
gh api repos/<user>/<repo-name>/pages -X POST -f "source[branch]=main" -f "source[path]=/"
```

Using `GITHUB_TOKEN`:
```bash
curl -s -X POST -H "Authorization: token $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/<user>/<repo-name>/pages \
  -d '{"source":{"branch":"main","path":"/"}}'
```

If Pages is already enabled (API returns 409 Conflict), ask the user:
"这个仓库已经开启过 GitHub Pages。是否覆盖现有配置继续？"

If the user says no, skip this step and tell them Pages was not modified.

### 7c. Wait for deployment

GitHub Pages takes 30-60 seconds to deploy. Give the user:
```
🚀 正在部署到 GitHub Pages…
   地址：https://<user>.github.io/<repo-name>/
   
   ⏳ 通常需要 30-60 秒生效，如果 404 就等一分钟再刷新。
```

## Step 8: Report completion

Tell the user the final URL and remind them of customization options:

```
✅ 幻灯片已上线！
   🔗 https://<user>.github.io/<repo-name>/

📝 后续可以自定义：
   • favicon：替换项目里的 favicon.ico 然后 git push
   • 主题色：编辑 custom.css 里的 CSS 变量
   • 代码高亮主题：改 css/highlight/ 目录下的 CSS
   • 幻灯片内容：编辑你原来的 .md 文件，重新走一遍流程
   • GitHub Pages 设置：https://github.com/<user>/<repo-name>/settings/pages
```

## Edge cases and fallbacks

### Markdown file has `---` in content (not frontmatter)
If `head -1` shows `---` but the frontmatter block is malformed or empty, treat it as "no frontmatter" and inject the defaults. The user's content won't be harmed since we only modify a copy.

### Private repository + GitHub Pages
GitHub Free tier allows public repos only for Pages. If the user wants a private repo:
- Tell them GitHub Pages on private repos requires a paid plan
- Offer: deploy publicly, or skip Pages and serve locally with `reveal-md --host`

### Mermaid diagrams
If the user's Markdown contains Mermaid code blocks, add this to `revealOptions` in the frontmatter before building:
```yaml
scripts: https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js
```
And tell the user mermaid support has been added.

### Large files / images
If the Markdown references local images, copy them alongside the `.md` file. The reveal-md static build automatically picks up relative image paths.

### Custom template
If the user provides their own template file path, use that instead of the bundled one:
```bash
reveal-md <md> --static . --assets-dir assets --template <user-template>
```

### Custom domain
If the user has a custom domain, after deployment:
```bash
echo "<custom-domain>" > <project-dir>/CNAME
git add CNAME && git commit -m "Add custom domain" && git push
```
Then tell them to configure DNS (usually a CNAME record pointing to `<user>.github.io`).

## Script reference

Here's a quick reference for the key commands in order:

```bash
# 0. Check environment
node --version && npm --version
reveal-md --version || npm install -g reveal-md
git --version
git config --global user.name && git config --global user.email
gh auth status || echo $GITHUB_TOKEN

# 1. Setup project
mkdir -p <project-dir>
cp <skill-assets>/template.html <project-dir>/template.html
cp <skill-assets>/custom.css <project-dir>/custom.css
cp <user-md> <project-dir>/slides.md

# 2. Build
cd <project-dir>
reveal-md slides.md --static . --assets-dir assets --template template.html

# 3. Clean markdown copy
rm slides.md

# 4. Deploy
git init && git add . && git commit -m "Deploy slide"
gh repo create <repo-name> --public --source . --push
gh api repos/<user>/<repo-name>/pages -X POST -f "source[branch]=main" -f "source[path]=/"

# 5. Done — share URL
echo "https://<user>.github.io/<repo-name>/"
```
