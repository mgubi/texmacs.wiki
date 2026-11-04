# TeXmacs Upsilon wiki

Design discussions about TeXmacs Upsilon, the fork `mgubi/texmacs` of GNU TeXmacs.

## Design discussions

- [[Agents and TeXmacs|Agents-and-TeXmacs]]: how AI agents, such as Claude, and people can work on the same TeXmacs document at the same time.
  - [[MCP server design|MCP-server-design]]: the proposed MCP server in TeXmacs and its API.
  - [[MCP server: security|MCP-security]]: what an agent may write into a document, why, what failed before the present rules, and the open questions.
- [[Code features|Code-features]]: tree-sitter and language servers for program code (the branches `wip_code`, `wip_ts` and `wip_lsp`, merged into `upsilon_texmacs`): the design decisions and the open questions.
  - [[Code lines|Code-lines]]: large source files as blocks of lines (the tag `code-lines`, #797, #798): goals, features, timings and possible developments.
- [[Static formulas in HTML|Static-formulas-in-HTML]]: formulas exported to HTML as inline SVG, typeset by TeXmacs (PR #770): the design decisions, the limits and the open questions.

The notes of the developers on the code itself stay in `src/docs` of the branch `upsilon_texmacs`; the list of changes is `src/docs/upsilon-changes.md`.
