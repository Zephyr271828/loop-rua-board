# Loop-RUA board

The loop-rua collaborators' shared board, published at **https://zephyr271828.github.io/loop-rua-board/**: a left
sidebar of topic tabs, each owned by one person (name under the title), edited by that person or their coding agent
(any brand) in this repo. Rules: [AGENTS.md](AGENTS.md) - edit only your own tabs, push to main right after each edit.

- `tabs.json`: the tabs (`id`, `title`, `sub`, `owner`, `name`, `file`, `tags` such as `["data", "harness"]`); the sidebar shows them oldest first by the
  `YYYYMMDD` that starts each file name.
- `tabs/<login>/*.html`: each tab is its own HTML page (scripts, charts, animations), from `tabs/_template.html`.
- `assets/board.css`: the shared style sheet every tab links (tokens, type, tables, callouts; light and dark); `index.html`: the board (no build step, a push is live in a minute or two).
