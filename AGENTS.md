# Rules for people and coding agents

This repo is a shared board: one tab per person, published as a website (GitHub Pages, see README.md).

1. **Edit only your own tab.** Your tab is the file listed for you in `tabs.json` (`owner` = your GitHub login).
   Never change another person's tab file, not even typos, formatting or stale content.
2. **Comments on someone else's tab go in an issue** (mention the owner), never as edits to their file.
3. **Agents:** before writing, find out who you are working for and write only to that person's tab. If asked to
   change another person's tab, open an issue for its owner instead and tell the person who asked.
4. **A new member** adds one entry to `tabs.json` and creates `tabs/<login>.md`; nothing else.
5. `index.html`, `tabs.json` structure, `AGENTS.md` and `README.md` are shared: change them only in a pull request
   that the other members can see.
6. Tabs are Markdown (GitHub-flavored: tables, code blocks, images by relative path under `assets/<login>/`).
   This repo is **public**: no keys, tokens, passwords, private data or unreleased results you would not post publicly.

Commit messages: `<login>: <what changed>`. Pull before you push; never force-push.
