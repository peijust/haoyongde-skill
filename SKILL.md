---
name: html-site-deploy
description: Deploy a folder of HTML files as a live website via Cloudflare Pages.
---

# HTML Site Deploy

## Trigger
User says "部署这个文件夹" / "发布网站" / "帮我部署成网站" / "一键部署 HTML"

## Overview
Bundle a folder of HTML files into a navigable website with a homepage, then deploy to Cloudflare Pages. After first-time setup, future deploys are one-command.

---

## Phase 0: Check Prerequisites (one-time per machine)

```bash
# wrangler installs to ~/.local/bin/ — add to PATH if not found:
export PATH="$HOME/.local/bin:$PATH"
which wrangler || npm i -g wrangler
wrangler whoami 2>&1 || wrangler login
```

If `wrangler login` is needed, tell user to open their browser and click "Allow".
**Important**: wrangler login credentials may not persist across shell sessions in Hermes. If you get "Not logged in" / "not authenticated" on a later deploy, re-run `export PATH="$HOME/.local/bin:$PATH" && wrangler login` — it's fast (OAuth via browser) and resolves it immediately.

---

## Phase 1: Prepare the Site

1. Confirm the target folder has at least one `.html` file
2. Create a deployment directory (e.g., `<original>-site/`)
3. Copy ALL HTML files into it, flattening subdirectories
4. Fix any relative cross-file links (e.g., `../reference/glossary.html` → `glossary.html`)
5. Create `index.html` as a visually clean homepage with:
   - Dark hero section with course/project title + stats
   - Card grid linking to each HTML file
   - Each card: badge (e.g., "第 1 课"), title, subtitle, hover effect
   - Footer with attribution
6. Add a "← 返回首页" nav link to every non-index HTML file (before `</body>`):

```html
<div class="home-nav"><a href="index.html">← 返回首页</a></div>
```

7. **Verify intra-site navigation links** — many course HTMLs have "下一课" / "上一课" as plain `<span>` text with NO `<a href>`. Scan every file for nav sections and ensure they are actual links. Common patterns to fix:

```
# BEFORE (broken):
<span>下一课：上下文管理 →</span>

# AFTER (fixed):
<span>下一课：<a href="0002-context-management.html">上下文管理 →</a></span>
```

Style the nav as centered, muted, with hover color change.

---

## Phase 2: Deploy to Cloudflare Pages

```bash
cd <deploy-dir>
# Create project if first time (pick a unique project-name):
wrangler pages project create <project-name> --production-branch main
# Deploy:
wrangler pages deploy . --project-name <project-name>
```

If project already exists, skip the `project create` step.

The deploy returns a URL like `https://<project-name>-<hash>.pages.dev/`.

---

## Phase 3: Verify

```bash
curl -sI --max-time 10 https://<deploy-url> | head -5
```

Expect HTTP/2 200.

---

## Pitfalls

- **522 error on first access**: Wait 5-10 seconds for CDN propagation, retry.
- **Project does not exist**: Must run `wrangler pages project create` first.
- **wrangler not logged in / "not authenticated"**: Login credentials can evaporate between shell sessions. Rerun `export PATH="$HOME/.local/bin:$PATH" && wrangler login` — OAuth via browser, takes 5 seconds.
- **wrangler "command not found"**: npm global packages install to `~/.local/bin/`. Prepend `export PATH="$HOME/.local/bin:$PATH"` to every deploy command, or use the full path `~/.local/bin/wrangler`.
- **Glossary/asset links broken**: Always flatten directory structure and fix relative paths.
- **Permanent URL vs deploy URL**: `wrangler pages project create` gives the clean URL (e.g., `https://engineering-governance.pages.dev/`), but the deploy step returns a hashed URL. Both work; the clean one may take ~5s to start resolving after first deploy.
- **Google Fonts import in CSS**: The deployed site will load fonts from Google. If user wants fully offline, remove `@import url('https://fonts.googleapis.com/...')` and rely on system fonts.
- **Pushing to GitHub from China**: GitHub API (api.github.com, port 443) is blocked by GFW. `gh auth login` device flow will time out with `read tcp ... operation timed out`. Workaround: use Gitee (码云) as mirror, or have user manually create repo on GitHub web and push via HTTPS with VPN/proxy. Do NOT retry `gh auth login` more than twice — it wastes time and frustrates the user.

---

## Example

User: "帮我把 ~/first-principles/ 部署成网站"

Result: `https://first-principles-71o.pages.dev/` with 6 HTML files (5 lessons + 1 glossary), index homepage with card navigation, all cross-links working.
