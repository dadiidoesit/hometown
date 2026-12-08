# AGENTS.md — published hometown site

This folder is a **git clone of the live site** (`dadiidoesit/hometown` → GitHub Pages at
dadiidoesit.github.io/hometown). Treat it as read-mostly.

**Scope for agent work here: review and design proposals — not edits, not commits, not pushes.**
The owner and Hermes own commits, pushes and publishing. If a change is needed, describe the change
(with the file and the exact anchor) and let them apply it.

## The one rule that wastes an afternoon

**`music.html` and `writing.html` are generated.** Each carries an inert
`<script type="application/json">` block, and the private office app (`00-WORK SETS/hometown-local-office/`,
forms on the Music and Writing tabs) rewrites the rendered listing from that JSON on every SAVE.
Hand-editing the rendered HTML is silently discarded the next time the owner saves that form.

- Source of truth: the embedded JSON block, or the office code that writes it.
- `photo.html` is different: its gallery reads the GitHub API at runtime and is **never** rewritten
  by the office. Do not "fix" it into a local manifest.
- `visual.html`, `about.html`, `index.html`, `dungeon*.html`, `record.html` are hand-maintained.

## House rules already frozen

`notes.txt` → **CONVENTIONS (FROZEN)** is the site's style law: lowercase hyphenated filenames,
`yyyy-mm_shortname` slugs, displayed date formats, 250×100 thumbnails, 1600px/500 KB full images,
128 kbps mp3, 900×700 popups, newest-first ordering (records chronological, appended at bottom),
empty alt text. **No CSS, no external dependencies, browser defaults throughout.** Read it before
proposing any markup, and never restyle toward a modern look — the old-fashioned rendering is the
deliberate design.

## Definition of done (if you are asked to change something)

```bash
cd "C:/Users/me/Documents/00-WORK SETS/hometown-local-office"
node office/tools/compile-site.js "C:/Users/me/Documents/GitHub/hometown"
```

Same check as `publish-hometown.bat` options 4 and 5: exits nonzero on broken links/JSON, writes
`office/compile-report.txt`. **5 link warnings are pre-existing** (missing covers/thumbs on music,
visual, about) — a new one is worth reporting.

## Never

- Never commit, push, or run the publisher.
- Never put office code, backgrounds or private art into this repo — it is public.
- Never assume "the new version isn't live" is a deploy failure: GitHub Pages rebuilds in about a
  minute, and the browser cache is the usual culprit. Settle it by hashing the served bytes against
  the file on disk before proposing a code change.
