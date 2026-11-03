# MCP server in TeXmacs: design

A proposal, for discussion: how TeXmacs serves the Model Context Protocol (MCP), so that an agent (Claude Code, Claude Desktop, any MCP client) can read, edit and check TeXmacs documents, whether or not the person has them open at the same time. The motivation and the approaches are on [[Agents and TeXmacs|Agents-and-TeXmacs]]; this page is the design that follows from them and from a survey of the code of `upsilon_texmacs` (November 2026). Nothing here is implemented yet.

The design has two parts, each useful without the other:

1. **Shared files**: several TeXmacs processes of the same user can open the same file at once and stay in sync, as live documents do, but with no server.
2. **`texmacs --mcp`**: a headless TeXmacs which serves MCP over stdio to one agent.

The agent runs its own `texmacs --mcp`; the person works in their own TeXmacs; when both open the same file, they share it.

## 1. Requirements

1. **Open or not.** The agent works on a document whether the person has it open or not, through the same API.
2. **No lost work.** An edit by the agent never overwrites a change of the person; a conflict is reported, not resolved silently.
3. **The person stays in control.** They see what the agent does, can refuse it, and can undo their own changes and the agent's separately.
4. **Structure, not text files.** The agent edits the tree of the document, through TeXmacs, never the `.tm` file behind its back.
5. **The agent can check its work**: errors, references, how a page looks.
6. **The person's window stays responsive.**
7. **Safe by default**: no evaluation of code; nothing reachable from outside the user's account.
8. **All three interfaces** (Qt, Cocoa, Vue) and the three systems.

## 2. What exists, and what does not

From a survey of the code:

| Need | Exists | Missing |
|---|---|---|
| Patches and states | the live documents (`utils/relate/live-document.scm`): patches with inverses, states, rebasing (`patch-pull`, `patch-co-pull`) | the same without the server, on ordinary files |
| Messages between processes | `tm_link` packets (`<length>\n<payload>`), sockets polled on the main thread, `string->object` | a local listener per file (Unix socket, or 127.0.0.1 on Windows) |
| Authors and undo | an author on every patch (`new-author`, `with-author`), selective undo which skips other authors' patches when they commute, grouping (`mark-start`, `mark-end`, `mark-cancel`) | an "undo the agent" command |
| Presence | `set-user-cursor`, `cancel-user-cursor` | names of participants |
| Proposals | `compare-versions` (`version-both` nodes), `version-retain`, three-way `merge-versions` | proposals made from a patch, not from the clipboard |
| Running without a window | `-headless` on Qt and Vue, whose event loops keep serving sockets with `-X` | `-headless` is not parsed in the Cocoa build (to check); no reader of standard input |
| JSON | a typed reader and writer (`json_to_typed_tree`, `typed_tree_to_json`), the LSP's JSON-RPC helpers | the MCP layer |
| Stable references | tree pointers (follow their node through edits), labels | an id registry |
| Checking and viewing | `tree-search-sections`, `search-labels`, `search-broken-references`, `search-broken-citations`, the log of messages, `print-pages-to-file`, `print-snippet` | errors per buffer (malformed markup gives no message); a page as an image without an external tool |
| Conversion | `convert` from LaTeX and Markdown snippets, and back | |

Constraints:

- **One thread.** Scheme and the editor run on the main thread; typesetting, export and rendering block their process while they run. With shared files this is no longer a problem for the person: heavy work runs in the agent's process.
- **The live documents' client can drop its own local edits** when a rebase fails. With shared files that must never happen to the person (section 4.4, where a study of the rebasing is summed up).

## 3. Shared files

### 3.1 Joining a file

When a TeXmacs opens a file, it looks for others of the same user which have it open:

- each open file is recorded in a per-user folder (`$TMPDIR/texmacs-<uid>/shared/`, mode 0700): one entry per file, keyed by its canonical path, with the socket of its host and its participants;
- if the file is already open elsewhere, the new process **joins**: it gets the current document and state from the host, instead of reading the file;
- else it opens the file as today and becomes its host.

The folder does not depend on `TEXMACS_HOME_PATH`, so that processes with different homes (as the agent's may have) find each other.

### 3.2 The host, and its priority

One participant per file is the **host**: it orders the patches, keeps the states, and writes the file. Hosting goes by priority:

1. **an interactive TeXmacs, that is the person, is always the host when it has the file open;**
2. otherwise a headless one (an agent) hosts; of several, the first to open the file;
3. when the person opens a file an agent hosts, hosting **moves to the person**: the agent sends its state, pauses for that moment, and goes on as a participant;
4. when the host closes the file, hosting passes to the next participant by priority; if the host dies, the next one takes over from its own copy, and the patches not yet confirmed are sent again;
5. two interactive TeXmacs of the same person on one file: the first opened hosts.

### 3.3 Patches

- Every participant sends its modifications to the host as patches made against a state, with its author, in `tm_link` packets over the local socket (no JSON, no login, no encryption: the socket is reachable only by the user).
- The host applies a patch made against its current state, assigns the next state, and broadcasts it to the others.
- A patch made against an older state is rebased onto the patches since (section 4.4), or refused.
- **The host's own edits, that is the person's, are applied directly and are never refused.**
- Cursors of the other participants are shown with their names (`set-user-cursor`).
- **What is shared**: the body, and the style and initial environment (page, language, packages). The latter live in the editor, not in the document tree, so each shared buffer keeps a small shadow tree `(meta (style ...) (initial ...))` which mirrors them, kept in step by hooks in both directions; patches address it (index 0) or the body (index 1), so that settings go through the same states, rebasing and history as text. References and auxiliary data (numbers, table of contents, bibliography) are not shared: each participant computes them by typesetting.

### 3.4 Saving

Only the host writes the file, with its usual checks and dialogs; a Save in another participant asks the host to save. Autosave runs in the host only.

### 3.5 Undo

Each process keeps its own undo history. Patches which come from others carry their author, so each person's Undo undoes their own changes (the selective undo of TeXmacs skips the others' patches when they commute). To be checked: how the archiver behaves under a stream of remote patches.

### 3.6 Changes from outside TeXmacs

A `git pull` or another editor changing the file while it is shared is not solved by this: as today, the host notices it at save time only. A later improvement: a watcher in the host, and a merge (`merge-versions`) with the shared state.

## 4. Agents

### 4.1 `texmacs --mcp`

The agent starts `texmacs --mcp` as its MCP server, over stdio, as MCP clients expect:

- a headless TeXmacs which serves the MCP tools (section 5), written in Scheme so that every build shares them;
- it reads JSON-RPC from its standard input (a new reader, polled on the main thread) and writes on its standard output, with all other output sent to a log file;
- it opens files as any TeXmacs does: shared with the person's TeXmacs when the person has them open, alone otherwise;
- typesetting, checks, export and page images run in this process, on its own copy of the document, kept in sync: they never slow down the person's window, and they never lag behind.

There is no separate program, and nothing to configure: `claude mcp add texmacs -- texmacs --mcp`.

A later option: the person's TeXmacs could also serve MCP over HTTP on localhost, for clients which support that transport, with no second process. It needs a small HTTP server in TeXmacs (none exists today).

### 4.2 An agent is a participant with less priority

An agent's process is marked as an agent when it joins a file. The host, the person's TeXmacs, applies the rules for agents:

- its patches are the ones rebased or refused, never the person's;
- in **propose** mode, the host turns each patch of an agent into a proposal (old and new version side by side, `version-both`), which the person accepts or rejects with the Version tools; the rule is enforced on the person's side, so an agent cannot bypass it;
- in **direct** mode, its patches are applied;
- in **read-only** mode, they are refused.

The person chooses the mode for each file from a menu; the default is propose for a file the person has open. When the person does not have the file open, the agent edits it directly (no one else to ask).

### 4.3 Addressing and conflicts for the agent

- Reads return opaque **handles** (`n17`) for the nodes they show, kept per session as tree pointers in the agent's process, with a hash of each node's content; the agent never sees paths.
- An edit names its handle and the hash it expects. If the node changed since the agent read it, the edit is refused with `conflict` and the node's current content; edits elsewhere in the document are not affected.
- The agent's patch then goes to the host, which may still have to rebase it onto edits the person made in the meantime (4.4).
- **One tool call, one undo step**: an edit is all or nothing (`mark-start`, `mark-end`, `mark-cancel`).

### 4.4 Rebasing

When an agent's patch was made against an older state, the host rebases it onto the patches since with the live documents' `patch-pull`:

1. **pull only when `patch-can-pull?` says so, else refuse** (`patch-pull` must never be called without it); the agent is told, reads again and retries;
2. **always check the result** as the live documents do: the rebased patch applies, and the co-pulled inverse leads back to the base with the agent's patch;
3. **strip `set_cursor`** from patches before sending them: they do not commute with most modifications;
4. **keep the inverses** of the recent patches in the host's history: computing them is the only part whose cost grows with the document.

A study (November 2026, headless, on the code of `upsilon_texmacs`; 55 written cases and 2,709 random ones) found:

- **never a wrong result**: every patch was either rebased correctly or refused, and every refusal was known in advance by `patch-can-pull?`;
- **rebased correctly**: edits in different paragraphs, in the same paragraph or the same word at different places, a paragraph inserted or deleted elsewhere, both inserting at the same place (the agent's text goes first, deterministically), rows and columns of a table added or removed, cells, equations (also wrapped in a fraction while the agent types), a tag changed or a paragraph wrapped in `strong`, a section moved elsewhere, and a burst of 50 keystrokes;
- **refused**: when the person deletes, replaces, splits or joins the node the agent edits (even where a person would see no conflict, e.g. Return pressed far from the agent's edit), deletes the row or section around it, or moves the section containing it; also a double delete of the same word;
- **cost**: under 1 ms per rebase in practice; about 30 ms to rebase across 1000 patches in a document of 1000 paragraphs, mostly computing inverses.

So refusing is conservative, never lossy. Later improvements: rebasing across a split or join which leaves the agent's text untouched, merging identical deletes, and a test suite of the Scheme side (the C++ side has `patch_test.cpp`).

The live documents' client does the opposite: when a rebase fails it drops its own local changes. Here the host never drops the person's changes; only the agent's patch is refused.

## 5. The API

Tool names and arguments are a first proposal. Every tool takes a `document`, a file path or an id from `list_documents`. Content in or out has a `format`:

- `texmacs` (the `.tm` syntax of a snippet; exact);
- `stree` (the Scheme form; exact);
- `latex` (a LaTeX snippet; converted; good for formulas);
- `markdown` (a snippet; converted; lossy for general documents);
- `text` (read only: the visible text, for reading cheaply).

### 5.1 Documents

| Tool | What it does |
|---|---|
| `list_documents` | the documents this agent has open, and those the person has open (shared files of the user): file, title, style, modified, whether the person has it open, the agent mode, the state |
| `open_document(path)` | opens a file (joining it if it is open elsewhere), returns its id |
| `create_document(path, style)` | a new document |
| `save_document(document)` | asks the host to save |
| `close_document(document)` | leaves the file |

### 5.2 Reading

| Tool | What it does |
|---|---|
| `get_outline(document)` | sections with titles, labels and handles: the map of a document, cheap |
| `read(document, node?, format, max_size?)` | the content of the document or of a node, with handles for its children and the state; long content is cut, with handles to continue |
| `find(document, query)` | nodes by text, by tag (`theorem`, `equation`), by label, or by section title, with a short context |
| `get_references(document)` | labels, references, citations, and the broken or duplicate ones |
| `get_changes(document, since)` | what changed since a state, and by whom: so that the agent sees the person's edits |

### 5.3 Editing

| Tool | What it does |
|---|---|
| `replace(document, node, content, format, expect)` | replaces a node; `expect` is the hash read with it |
| `insert(document, anchor, where, content, format)` | before, after, or as the first or last child of a node |
| `delete(document, node, expect)` | removes a node |
| `edit_text(document, node, old, new, expect)` | replaces one occurrence of a string inside a paragraph, keeping its markup: the form models use best |
| `undo_agent(document, steps?)` | undoes the agent's last steps |
| `list_proposals(document)`, `withdraw_proposal(document, proposal)` | its pending proposals (mode propose) |

Each edit says whether it was applied, proposed or refused, with the new handles.

### 5.4 Checking and viewing

| Tool | What it does |
|---|---|
| `check(document)` | typesets and returns the problems: undefined references and citations, duplicate labels, malformed markup (found by a scan of the tree, since the typesetter only draws it), missing images, messages of the converters and of BibTeX, each with a handle when it has a place |
| `render(document, page or node, dpi?)` | an image of a page or of a node (a formula, a figure) |
| `export(document, format, path)` | PDF, LaTeX, HTML, Markdown |

All of these run in the agent's process.

### 5.5 Notifications

Each document is an MCP resource (`texmacs://document/<id>`); the agent can subscribe and gets `notifications/resources/updated` when the person changes it.

### 5.6 Not in the API

No evaluation of Scheme or of any code, no plugin sessions, no access to preferences, to files outside the documents, or to the network.

## 6. Security

- Shared files: the per-user folder (0700) and the sockets are reachable only by the user's own processes, which can already read and write the files anyway.
- `texmacs --mcp` is started by the agent and talks only over its stdio; it can open the files the user can open, as the agent could with a text editor, but through TeXmacs. Optional limits: a list of folders, read-only.
- The person's TeXmacs decides, as host, what an agent may do with a file the person has open (4.2). A preference can make it refuse agents altogether, or ask on the first join of an agent.

## 7. Open questions

- **Merges a person would not want**: `patch-pull` merges an agent's edit and a person's edit of the same word at different places. Proposed default: an agent's edit carries the hash of its node (4.3) and is refused when the person changed that node since the agent read it, even when a rebase is possible; edits of other nodes are rebased. An agent may pass no hash to accept the merge.
- **Proposals saved in the file**: pending proposals are markup in the document, so they are saved with it. Keep them only on screen instead?
- **Hosting handover** in the middle of a burst of patches, and a host which dies: how much must be confirmed before a patch is final?
- **What the model reads**: `text` and `markdown` are cheap but lossy; `texmacs` is exact but long. Is a compact exact form needed?
- **Several agents** on one file: separate authors and handles enough, or claims on sections?
- **Two machines**: shared files are local; the TeXmacs server's live documents remain the way to share across machines, and a headless TeXmacs could join one as a participant later.
- **Cocoa headless**: needed if the agent's TeXmacs on a Mac is the Cocoa build; a Qt or Vue headless build works too, since participants of a shared file can be of any build.

## 8. Steps

1. **Shared files** between interactive TeXmacs processes: joining, the host and its priority, patches, saving, cursors. Useful on its own (two windows of the same person on one file), and testable with two headless processes.
2. **`texmacs --mcp`, read only**: the stdin reader, `list_documents`, `open_document`, `get_outline`, `read`, `find`, `get_references`. Usable by an agent to read papers, also those the person has open.
3. **Editing**: handles, `replace`, `insert`, `delete`, `edit_text`, authors and undo steps, `undo_agent`; direct mode.
4. **Proposals and modes**, enforced by the host.
5. **Checking and viewing**: `check`, `render`, `export`; Cocoa headless.
6. **Notifications** and `get_changes`.

Each step comes with its tests (two headless TeXmacs sharing a file; a test MCP client).
