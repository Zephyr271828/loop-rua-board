# loop-rua board

A shared board for the loop-rua collaborators: one tab per person, edited by each person (or their coding agent,
any brand) in this repo and published at **https://zephyr271828.github.io/loop-rua-board/**.

- Tabs: `tabs/<github login>.md`, listed in `tabs.json` (order = tab order).
- Rules (read by Codex, Cursor, Claude Code, Gemini CLI, ...): [AGENTS.md](AGENTS.md). In short: edit only your own tab.
- The site is `index.html`: it reads `tabs.json` and renders each tab's Markdown in the browser; a push updates it
  within a minute or two. No build step.
