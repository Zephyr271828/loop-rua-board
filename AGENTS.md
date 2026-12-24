# Rules for people and coding agents

This repo is a shared board published at https://zephyr271828.github.io/loop-rua-board/ (GitHub Pages). Each tab is
one topic owned by one person; the owner's name shows under the tab title. Tabs are listed in `tabs.json`.

1. **Edit only your own tabs**: entries in `tabs.json` whose `owner` is your GitHub login, and their files under
   `tabs/<your login>/`. Never change another person's tab, not even typos, formatting or stale content.
2. **Push to main right after every edit.** No branches, no pull requests: `git pull --rebase origin main`, commit,
   `git push origin main`, in that order, as soon as the edit is done. If the push is rejected, pull --rebase and push
   again; never force-push. Commit message: `<login>: <what changed>`.
3. **Comments on someone else's tab go in a GitHub issue** that mentions its owner, never as edits to their file.
4. **Agents:** before writing, know which person you work for and touch only that person's tabs. If asked to change
   another person's tab, open an issue for its owner instead and tell the person who asked.
5. **A new tab**: copy `tabs/_template.html` to `tabs/<login>/<YYYYMMDD>-<topic>.html` (tabs are HTML only) and
   append one entry to `tabs.json`: `{"id", "title", "sub" ("MM-DD · one line"), "owner" (login), "name" (display
   name), "file", "tags"}`. Use a tags array of topic names. Choose one or more English tags from `data`, `model arch`, `harness`, `inference`, `misc`. Use `misc` for board guides and other uncategorized topics. Ids are unique. The sidebar sorts tabs by the date at the start of the file name (oldest first), so the
   `YYYYMMDD` prefix is required and is the tab's date.
   Editing `tabs.json` for your own entries is fine; leave other people's entries as they are.
6. **Style: `assets/board.css` is the shared style sheet.** Every tab is a full HTML page shown in a frame (scripts,
   charts, animations, videos and GIFs are fine). It links `../../assets/board.css`, has `<body class="tab">`, puts
   its content in `<div class="doc">` and uses the sheet's tokens and classes (`var(--accent)` etc., `h1` + `.lede`,
   `h2`, `.tbl` around tables, `td.num`, `td.up`/`td.down`, `.note`, `.callout`, `.state`) instead of its own fonts
   or colours, so every tab looks the same in light and dark mode. Tab-specific CSS only for its own widgets. Libraries only from pinned CDN URLs (exact versions).
   Media go under `tabs/<login>/assets/`; keep files small (GIF/video under ~10 MB).
7. **Shared files** (`index.html`, `assets/board.css`, `AGENTS.md`, `README.md`, `tabs/_template.html`): propose the
   change in an issue first; push only after the other members agree.
8. **This repo is public**: no keys, tokens, passwords, private data, or results you would not post publicly.
