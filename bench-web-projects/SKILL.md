---
name: bench-web-projects
description: How to build, verify and deliver websites, web apps, games and dashboards inside Bench, where the person cannot open a server and sees pages only through the sandboxed Preview panel. Use for any HTML, CSS, JavaScript or frontend request, including fixing a broken page.
metadata:
  scope: "runtime"
  kinds: ""
  triggers: "website, web site, web app, webapp, landing page, homepage, web page, webpage, html, css, javascript, frontend, front-end, static site, preview, portfolio, blog, dashboard, game, browser, responsive, ui, react, vue, svelte, tailwind, form"
  priority: "9"
---

# Bench Web Projects

Pages are shown to the person only through the **Preview panel** (`open_preview`) and delivered with `offer_download`. Build for that reality.

## What the Preview panel really does
- It serves files from this chat's workspace. A folder opens its `index.html`. **Relative paths work**: `styles.css`, `js/app.js`, `images/hero.svg` all load.
- It runs the page in a **sandboxed frame without same-origin rights**. Consequences you must design for:
  - `localStorage`, `sessionStorage`, cookies and IndexedDB **throw errors**. Wrap every use in `try/catch` and fall back to an in-memory object, so the page still works.
  - No service workers. No requests to your own server (there is none). `fetch` to third-party APIs works only if that API allows cross-origin requests.
  - Forms, scripts, pop-ups, modals and downloads are allowed. A `<form action="...">` has no backend here: handle submit in JavaScript (validate, show a confirmation) and tell the person a real backend or form service is needed once the site is live.
- External CDN scripts and fonts load when the person's network allows. For reliability prefer **no dependencies**; when you use a library, pin the version in the URL.
- Console output and errors of the page appear in the person's Preview console. **You cannot read them**, so verify with the checks below.
- You cannot start or visit a server for the person (`localhost` is unreachable to them). Never tell them to "open localhost".

## Defaults that work
- One folder, `index.html` as entry. Up to about 400 lines: a single `index.html` with inline `<style>` and `<script>`. Larger: split into `index.html`, `styles.css`, `app.js` (and `images/` only if needed).
- Images: use inline SVG, CSS gradients or emoji. Use `generate_image` only when a real picture is essential (it costs the person credits). Never hotlink random image URLs.
- Always include: `<!doctype html>`, `<html lang>`, a real `<title>`, `<meta name="viewport" content="width=device-width, initial-scale=1">`, semantic landmarks (`header`, `main`, `footer`), labels on inputs, alt text.
- CSS: mobile-first, relative units, a small set of CSS variables for color and spacing, `prefers-reduced-motion` respected, visible focus styles.
- Keep logic in plain functions (`function total(items) {...}`) separate from DOM code. Then it can be tested with `node`.
- Design quality comes from specific decisions (palette, type, spacing, real copy), not from effects. Read `frontend-design` when the look matters.

## Verification ladder (do all that apply, in this order)
1. **JavaScript syntax**: `node --check app.js` for each `.js` file. Inline scripts: move them to `app.js` first, or check the logic through step 4.
2. **Structure and references**: write the script below to `_check.py` with `write_file`, run `python3 _check.py`, fix what it reports, then remove it with `delete_path`. (Heredocs are not available in restricted shells, so use `write_file`.)
3. **Behavior of the logic**: if the page has real logic (calculations, filtering, game rules), put it in a `.js` file with a guarded export (`if (typeof module !== "undefined") module.exports = { total };`) and run a short `node -e` check or a small test file with `node --test`.
4. **Eyes**: `open_preview` the page so the person sees it. State plainly that you could not look at the rendered result yourself. Use `analyze_image` only if the person gives you a screenshot.

```python
import html.parser, pathlib, re

VOID = {"area", "base", "br", "col", "embed", "hr", "img", "input", "link", "meta", "source", "track", "wbr"}
problems = []


class Page(html.parser.HTMLParser):
    def __init__(self, path):
        super().__init__()
        self.path, self.stack = path, []

    def handle_starttag(self, tag, attrs):
        if tag not in VOID:
            self.stack.append(tag)
        for k, v in attrs:
            if k in ("src", "href") and v and not re.match(r"(https?:|//|mailto:|tel:|data:|#|javascript:)", v):
                if not (self.path.parent / v.split("#")[0].split("?")[0]).exists():
                    problems.append(f"{self.path}: missing file {v}")

    def handle_endtag(self, tag):
        if tag in VOID:
            return
        if tag in self.stack:
            while self.stack[-1] != tag:
                problems.append(f"{self.path}: <{self.stack.pop()}> is never closed")
            self.stack.pop()
        else:
            problems.append(f"{self.path}: stray </{tag}>")


for f in pathlib.Path(".").rglob("*.html"):
    if any(part in ("node_modules", ".git") for part in f.parts):
        continue
    page = Page(f)
    text = f.read_text(errors="ignore")
    page.feed(text)
    problems += [f"{f}: <{t}> is never closed" for t in page.stack]
    if "<title>" not in text.lower():
        problems.append(f"{f}: no <title>")
    if "viewport" not in text.lower():
        problems.append(f"{f}: no viewport meta tag")
    if re.search(r"(?<!try \{ )(localStorage|sessionStorage)\.", text) and "try" not in text:
        problems.append(f"{f}: storage used without try/catch (the preview blocks it)")
print("\n".join(problems) or "OK: html balanced, local files exist")
```

## Delivering
- Show it: `open_preview` with the workspace path (`site/index.html`). Markdown documents work too.
- Give it: `offer_download` with the project folder (zipped automatically). Mention how to host it (any static host works) in one sentence if relevant.
- Final message: what the page does, which parts are placeholders, what you verified and what only the person can judge (look and feel).

## Common traps
| Trap | Fix |
|---|---|
| Page works in your head, blank in Preview | A thrown error at load. Wrap storage in `try/catch`, check `node --check`, check script paths |
| `localStorage` "not allowed" | Memory fallback object, saved state is a bonus, never a requirement |
| Asset 404 | Paths are relative to the HTML file, no leading `/` |
| Huge single file | Over 3 MB the Preview cannot attach its console hook; keep pages light |
| Framework needing a build | Not previewable here. Use plain files, or deliver a build script plus a prebuilt static output |
