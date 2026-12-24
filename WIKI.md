# quisqueya-taxes-preview wiki

## Protocol

Every AI working in this repo follows these steps before any task.

1. Read this whole wiki first.
2. Verify it against `git log` and the open PRs (`gh pr list --repo mdipresreyes-lab/quisqueya-taxes-preview`). Fix every disagreement before you start. The repo wins over the wiki.
3. Update this wiki before ending any session that changed code, config or state.
4. Sign and date-stamp every entry with agent name, machine, date and why. Format: `[2026-12-24, Claude Code on M5] Changed X because Y`. For a recorded fact, the why is its source.
5. Keep this file under 200 lines. Shorten old Session log entries first.
6. Never delete a locked decision or a dead end without Manny's word. Mark it SUPERSEDED, sign the mark, and leave the entry in place.
7. Mark anything you could not verify UNVERIFIED. Never put secrets, tokens, passwords or personal data in this file.

## What this is

[2026-12-24, Claude Code on M5] Section written from the file tree, `index.html` and all six commits, because this wiki is new. This repo is public, so everything here is public too.

- **Purpose:** static preview build of the Quisqueya Taxes wireframe prototype, for client demo only (repo description).
- **Contents:** built output only: `index.html`, `assets/`, `.gitkeep`. No source code, tests or CI.
- **Runs at:** https://mdipresreyes-lab.github.io/quisqueya-taxes-preview/ (answered 200 on 2026-12-24).
- **Deployed by:** GitHub Pages, from the root of `main`. Every push or merge to `main` republishes the site.
- **Depends on:** the prototype's source project, which is not in this repo. Which source commit made the current files: UNVERIFIED.
- **Depended on by:** the client demo link. Nothing else found.

## Locked decisions

- [2026-12-24, Claude Code on M5] Client demo only. This is a preview, not the production site. Source: repo description.
- [2026-12-24, Claude Code on M5] 2026-08-29: the client-approved revision is the base: real brand assets, corrected business data, and no Manus location link. Source: commit 0cb436a.

## Current state

- [2026-12-24, Claude Code on M5] Latest change is 8adf655 (2026-08-29): real refund-tracker icons. The same day added the round-2 client edits (4e1e68e: five-person team, real Google reviews, live map embed, font and label fixes) and the staff photos (f0c6da5).
- [2026-12-24, Claude Code on M5] No open PRs on 2026-12-24, and no change since 2026-08-29. Whether this preview link is still in use: UNVERIFIED.

## Dead ends

- [2026-12-24, Claude Code on M5] The first build (39dd096, 2026-08-24) needed a routing fix and was replaced the same day by 7930b4f. Source: commit messages. No other dead ends are recorded.

## Gotchas

- [2026-12-24, Claude Code on M5] The site lives under `/quisqueya-taxes-preview/`, and the asset links in `index.html` carry that prefix. A build made for the domain root would load a blank page here. Source: `index.html`.
- [2026-12-24, Claude Code on M5] File names in `assets/` are hashed build output. Do not edit them by hand, because the next build replaces them.
- [2026-12-24, Claude Code on M5] Copying a new build over the root can remove `WIKI.md`, `CLAUDE.md` and `AGENTS.md`. Put them back in the same commit.
- [2026-12-24, Claude Code on M5] There is no `.nojekyll` file, so GitHub Pages also processes Markdown files in the root. Never add client data or internal notes here.

## Session log

- [2026-12-24, Claude Code on M5] Created this wiki, `CLAUDE.md` and `AGENTS.md` from a fresh read of the repo, because every AI working here needs the same context. No site files changed.
