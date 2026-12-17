---
name: new-project
description: Playbook for starting a project. Use when asked to build, create, scaffold or start an app, website, game, API, bot, tool or any new codebase, before writing the first file.
---

# New Project

The first hour decides the project. A thin version that runs beats a large one that has never been started, so get one path working end to end, then widen it.

## 1. Settle the brief
- Restate the goal in one line: who uses it, the one thing it must do, and how you will know it works.
- Fill gaps with sensible defaults and state them. Ask one question (ask_user) only when the answers would lead to different projects, for example which platform, or whether real payments are involved.
- If the user asked for ideas or a plan, give that and stop.

## 2. Look before creating
- List the workspace. If there is already code, this is not a new project: read it and follow its language, layout and conventions.
- Check the tools you plan to rely on actually exist here (for example `python3 --version`, `node --version`, or try the install) before designing around them.

## 3. Choose the smallest stack that does the job
| The user wants | Default |
|---|---|
| A page, site, game or visual tool they will look at | Static HTML, CSS and JavaScript, because it opens in the preview with no server |
| A backend or API | Python with Flask or FastAPI, or Node if they use JavaScript |
| A command-line tool or automation | One Python file plus its tests |

The user's choice of stack always wins. Add a framework, database or build step only when a requirement needs it.

## 4. Plan
For three or more steps call todo_write. Order the items as: a walking skeleton (the thinnest version that runs), then one feature per item, then verification and handover.

## 5. Lay out the project
- One folder per project.
- A README with what it is and the exact command to run it.
- Dependencies declared in requirements.txt or package.json.
- Secrets read from environment variables, with names listed in .env.example. No keys in code.

## 6. Build
- Write complete files. No "TODO", placeholder functions or "rest of the code here".
- Use real content that fits the subject, not lorem ipsum.
- Cover the states a user will hit: empty, loading, error, bad input, and a narrow phone screen for anything visual.
- Download only what is needed; this workspace has size limits.

## 7. Prove it works
Run a check that exercises what you built, after the last edit.
- Python: run the program or its tests. For a web backend, call the routes with the framework's test client, since the user cannot open a server here.
- JavaScript: `node --check` catches syntax only, so also run the logic (a small script that imports and calls it).
- HTML: confirm every referenced file exists and every id the script looks up is in the page, then open_preview.
If something could not be run here, say exactly what and why.

## 8. Hand over
Show it (open_preview), give it (offer_download), then in a few sentences say what was built, how to run it, the assumptions you made and what is not verified.
