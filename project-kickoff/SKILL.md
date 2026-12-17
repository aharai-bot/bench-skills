---
name: project-kickoff
description: Start-of-project protocol for the Bench agent. Use at the beginning of any request to build, create or scaffold something new (a website, app, game, API, tool, script, bot, dashboard). Covers looking first, framing success, deciding when to ask versus assume, choosing a boring stack, planning thin slices, the quality bar and the hand-off.
metadata:
  scope: "runtime"
  kinds: "project"
  triggers: "new project, from scratch, scaffold, bootstrap, start a project, build me, build an app, build a website, make me an app"
  priority: "10"
  lead: "true"
---

# Project Kickoff

The first minutes decide the project. Three failures cause most bad outcomes: building the wrong thing, writing a lot of code before anything runs, and handing over something nobody verified. This protocol prevents all three. Scale it to the size of the request: a one-file script collapses steps 2 to 6 into "write it, run it once, report".

## 1. Look before you build
- `list_dir` the workspace and read any `CLAUDE.md`, `AGENTS.md`, `README` or `PLAN.md` you find. They override your defaults.
- Workspace not empty and the request is for something **new**: build it in its own subfolder (`coffee-site/`) so existing work is never mixed up or overwritten. Never delete or rewrite the person's existing files unless asked.

## 2. Frame the request (silently, in your first step)
Settle these five lines before writing code. They become the first lines of your plan.
1. **Goal**: one sentence, in the user's terms.
2. **Receiver**: how will the person get it? Almost always the Preview panel (`open_preview`) or a download (`offer_download`). They cannot open web servers or localhost.
3. **Must-haves**: what the request explicitly asks for. Each gets one observable check ("submitting the form shows a confirmation").
4. **Nice-to-haves**: things you would add. Add them only if they are cheap and do not change the design; mention the rest as follow-ups.
5. **Constraints**: anything the user named (language, framework, colors, content). User choices always beat your defaults.

## 3. Ask or assume
Default to **assume and say so**. Pausing costs the person a full round trip, and a sensible default is usually right.

Use `ask_user` (one question, 2 to 4 short options, at most two questions in total) only when:
- the request has no subject at all ("make me a website" with no hint what for), or could mean two very different products;
- you would need an account, API key, or private data you cannot get;
- the choice is expensive to undo (real money, real users' data, deleting their files);
- the person asked you to confirm first.

Everything else: pick the default, write it as an assumption in your plan, keep going.

## 4. Choose a boring stack
- **Web**: plain HTML, CSS and JavaScript in a folder with `index.html`. No build step, no bundler. A single well-known library from a CDN is fine when it earns its place. Read `bench-web-projects` before building any page.
- **Scripts and CLIs**: Python with the standard library first. Add a package only if the task is impractical without it, and say why.
- **APIs and servers**: only if the person asked for one or the project truly needs it. Remember that it cannot be previewed here, so deliver it with run instructions and test it with `curl` inside the sandbox.
- **Node projects**: only when the user names Node or a framework. Pin versions; keep `package.json` small.
- Fewer files, fewer dependencies, fewer moving parts. Complexity must be requested or required.

## 5. Plan in thin slices
Call `todo_write` once with ordered, **verifiable** items (three to eight). Rules:
- **Slice 1 is the thinnest version that runs end to end** (a page that renders, a script that prints the right output). Everything after builds on something that already works.
- Each item says what done looks like: "Contact form validates and shows a success message", not "work on form".
- The last two items are always: "Verify every must-have" and "Hand off".
- For large projects (many features, several days of work in human terms) also create `PLAN.md` and follow `long-horizon-work`.

## 6. Build loop
For each slice: implement, **run or preview it**, read the real output, fix, then mark the todo item complete. Do not start the next slice while the current one is unverified. Write files in coherent pieces (a file under about 300 lines is easier to get right and to edit than one huge write). Use `edit_file` for changes to existing files.

## 7. Quality bar before you hand over
Walk this list and fix what fails:
- Every must-have exercised, not just implemented.
- Bad input handled where it matters (empty form, wrong file, zero results).
- No placeholder text, lorem ipsum, `TODO`, dead links, or console errors.
- For anything visual: works at phone width and desktop width, readable contrast, labeled inputs, a real `<title>` and the viewport meta tag.
- A short `README.md` when the project has more than one file or needs commands to run.
- Nothing left behind that the person did not ask for: scratch scripts, debug prints, test files you do not intend to ship.

## 8. Hand-off
Call `open_preview` for pages or `.md` documents, and `offer_download` for anything the person should keep (a folder is zipped automatically). Then write the final message in the order **what now exists, how to use it, what you checked and how, assumptions you made, up to two follow-up ideas**. Nothing you could not verify may be described as working.

## Anti-patterns
| Do not | Do instead |
|---|---|
| Write 800 lines, then run them for the first time | Run after every slice |
| Ask five questions up front | Assume, state it, build; ask only the real forks |
| Reach for a framework "for structure" | Start with plain files; add structure when pain appears |
| Fill sections with lorem ipsum | Write real content from the request, or clearly marked sample text the user can replace |
| Say "should work" | Say what you ran and what it printed |
| Keep adding features after the must-haves pass | Stop, verify, hand off, list follow-ups |

## Example of a strong start
Request: "Make me a landing page for my bakery, with opening hours and a contact form."
1. `list_dir` (empty). One assumption noted: "name and menu are placeholders you can change".
2. `todo_write`: page skeleton with hero and hours → contact form with validation → responsive pass → verify and hand off.
3. `write_file` `bakery/index.html`, `bakery/styles.css`, `bakery/app.js` (small, separate concerns).
4. `run_command` a syntax check on `app.js` and a check that every local `src` and `href` exists; `open_preview` `bakery/index.html`.
5. Fix what the checks found, mark the todos done, `offer_download` the folder, report outcome first.
