# jastterm

A terminal / `kubectl` inspired Hugo theme for jast-bytes.de: a terminal window with a
`kubectl describe` style profile panel, Markdown-style headings, tree-drawn nested lists
and a vim/tmux-like status bar. It follows the visitor's light/dark preference and turns
off the typing and cursor animations when reduced motion is requested.

Settings live in the site's `config.toml` under `[params.terminal]` (prompt user and host,
role, kube context, and the key/value `facts` shown in the sidebar); `avatar`, `description`
and `social` are read from `[params]` as before.

Fonts: [JetBrains Mono](https://www.jetbrains.com/lp/mono/), licensed under the SIL Open
Font License 1.1 (`static/fonts/OFL.txt`).

Switch back to the previous theme by setting `theme = "m10c"` in `config.toml`.
