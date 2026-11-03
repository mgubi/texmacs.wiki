# MCP server in TeXmacs: design

A proposal, for discussion: how TeXmacs serves the Model Context Protocol (MCP), so that an agent (Claude Code, Claude Desktop, any MCP client) can read, edit and check TeXmacs documents, whether or not the person has them open at the same time. The motivation and the approaches are on [[Agents and TeXmacs|Agents-and-TeXmacs]]; this page is the design that follows from them and from a survey of the code of `upsilon_texmacs` (November 2026). Nothing here is implemented yet.

## 1. Requirements

1. **Open or not.** The agent works on a document whether the person has it open in a window or not, through the same API.
2. **No lost work.** An edit by the agent never overwrites a change of the person, and the reverse; a conflict is reported, not resolved silently.
3. **The person stays in control.** They see what the agent does, can refuse it, and can undo their own changes and the agent's separately.
4. **Structure, not text files.** The agent edits the tree of the document, through TeXmacs, never the `.tm` file behind its back.
5. **The agent can check its work**: errors, references, how a page looks.
6. **The window stays responsive.** Nothing heavy runs in the person's TeXmacs while they work.
7. **Safe by default.** Off until enabled; local only; no evaluation of code.
8. **All three interfaces** (Qt, Cocoa, Vue) and the three systems.

## 2. What exists, and what does not

From the survey (file references in the code):

| Need | Exists | Missing |
|---|---|---|
| A local listener | the TeXmacs server (all interfaces, its own protocol, login); WebSockets on Qt only (PR #332); Qt's single-instance socket (accepts only `load-buffer`, not on macOS) | a loopback or Unix-socket listener on every interface |
| JSON | C++ reader and writer with types (`json_to_typed_tree`, `typed_tree_to_json`), Scheme glue, the LSP's JSON-RPC helpers | an MCP layer |
| Running without a window | `-headless` on Qt and Vue, whose event loops keep serving sockets with `-X` or `-server` | `-headless` is not parsed in the Cocoa build (to check) |
| Documents without a window | `buffer-load`, `load-buffer :background`, passive views (`view-passive`), `buffer-save` | view-less buffers have no undo and are never "modified": a passive view is needed |
| Stable references | tree pointers (follow their node through edits; used by the AI translation), embedded `label` and `locus` ids | an id registry; paths are global and shift |
| Authors and undo | an author on every patch (`new-author`, `set-author`, `with-author`), selective undo which skips the patches of other authors when they commute, grouping (`mark-start`, `mark-end`, `mark-cancel`) | an "undo the agent" command; author names |
| Proposals | `compare-versions` (`version-both` nodes), `version-retain`, three-way `merge-versions` | a way to propose without the clipboard and the cursor |
| Concurrency of edits | one thread; the live documents' optimistic states and patch pull (OT-like) | a revision counter per buffer |
| Presence | `set-user-cursor`, `cancel-user-cursor` | |
| Checking | `tree-search-sections`, `search-labels`, `search-broken-references`, `search-broken-citations`, the global log of messages (`get-debug-messages`) | errors per buffer; malformed markup gives no message at all |
| Viewing | `print-pages-to-file` (PDF), `print-snippet` (a subtree as PNG, unverified headless on Cocoa and Vue) | a page as an image without an external rasteriser |
| Conversion | `convert` from LaTeX and Markdown snippets to trees, and the reverse | |
| A change of the file on disk | a check of the date at save only | any watcher |

Constraints which shape the design:

- **One thread.** Scheme and the editor run on the main thread; every request has to be handled there, and typesetting, export and rendering block the window while they run.
- **Agents start MCP servers as subprocesses over stdio**, while the person's TeXmacs is already running, and nothing in TeXmacs reads its own standard input.

## 3. Architecture

```
 agent (MCP client)
     |  stdio, JSON-RPC (MCP)
 texmacs-mcp  (small bridge program)
     |  local socket, JSON-RPC, token
     +-------------------------+
     |                         |
 the person's TeXmacs      a headless TeXmacs ("worker")
 (owns the documents        (owns the documents nobody has open,
  open in its windows)       and runs the heavy checks)
```

### 3.1 The bridge: `texmacs-mcp`

A small program shipped with TeXmacs (C++, no dependency), which the agent starts as its MCP server over stdio:

- it finds the running TeXmacs instances (3.3) and forwards each request to the one that owns the document;
- if none runs, or for a document no instance has open, it starts a headless worker (`texmacs -headless -X --agent`) and stops it after a period without requests;
- it carries no logic of documents: the MCP tools are implemented inside TeXmacs, in Scheme, so that every interface and both modes share them.

### 3.2 The agent endpoint in TeXmacs

Each TeXmacs can open an **agent endpoint**:

- a Unix-domain socket (macOS, Linux) with mode 0600, or a TCP port on 127.0.0.1 (Windows), never another interface;
- served on the main thread: the listening socket is polled by a link processor (`add_link_processor`), as the LSP client does, on Qt, Cocoa and Vue alike; no reader thread touches Scheme;
- messages are newline-delimited JSON-RPC (as MCP over stdio), parsed with the typed JSON converter;
- each request is handled in one go, with a time budget; a heavy request is either sent to the worker or answered with a "busy" error, never left to freeze the window.

### 3.3 Discovery and authentication

Each endpoint writes a file `$TEXMACS_HOME_PATH/system/agent/<pid>.json` (mode 0600): the socket, a random token, the process id, the interface, the version, and whether it has windows. The bridge reads these files, drops those of dead processes, and sends the token with its first request. Only the user who owns the home folder can read the token.

### 3.4 Who owns a document

**One file, one owner.** A document is edited in exactly one TeXmacs at a time, as a buffer:

1. if an instance has the file open (in a window, or in the background), that instance owns it;
2. else, if the person's TeXmacs runs, the document is opened there in the background (`load-buffer :background`), with no window, so that if the person then opens it they get the same buffer with the agent's changes;
3. else the worker opens it.

The agent never writes a `.tm` file directly; saving goes through `buffer-save` of the owner. When the person opens a file which the worker owns, the worker saves and closes it first (the owners coordinate through the discovery files).

**Requirement 1** follows: the agent calls the same tools; the bridge routes them to the owner.

### 3.5 Concurrency: revisions, handles and conflicts

- **Revision.** Each buffer gets a counter, increased by every modification (whoever makes it). Every answer carries the revision it reflects.
- **Handles.** The agent never sees paths. Reads return opaque handles (`n17`) for the nodes they show, kept per session in a registry of tree pointers, together with a hash of the node's content at the time of the read. A handle survives edits elsewhere; it is released at the end of the session.
- **Optimistic edits.** An edit names its target handle and the hash it expects. If the node changed since the agent read it (by the person or another agent), the edit is refused with `conflict` and the node's current content and handle, and the agent tries again. Edits elsewhere in the document do not conflict.
- **Persistent anchors.** For references which must outlive a session, the agent uses labels (`label` tags) already in the document; it does not add ids of its own unless asked.

### 3.6 Authorship, undo and presence

- Each agent session is a separate **author** (`new-author`); its edits are applied with that author, in a passive view when the buffer has no window, and committed at once, so that they are archived and the buffer is marked modified.
- **One tool call, one undo step** (`mark-start` / `mark-end`; `mark-cancel` when the call fails halfway: a call is all or nothing).
- The person's Undo skips the agent's steps where they commute (selective undo exists); an **Undo agent** command (menu and tool) undoes the agent's last steps from a log of inverse patches.
- **Presence**: the agent's cursor is shown at the node it last read or changed (`set-user-cursor`, with its name), and a message in the footer says what it is doing.
- To fix in the editor: an edit by another author cancels the person's selection in every view (`post_notify`); it should keep it when the edit does not touch it.

### 3.7 Direct edits and proposals

Each document has an **agent mode**:

- **propose** (the default for a document open in a window): an edit is inserted as a proposal, the old and the new version side by side (`version-both`, from `compare-versions`), which the person accepts or rejects with the tools of the Version menu; the agent can list and withdraw its proposals. Caveat: pending proposals are saved with the file as markup.
- **direct** (the default for a document nobody has open): the edit is applied.
- **read-only**: the agent can only read and check.

The person changes the mode from a menu; the agent can ask for a mode but not change it.

### 3.8 Heavy work

Typesetting, checking, export and rendering of a large document can take seconds. When the owner is the person's TeXmacs, these run in the worker, on a snapshot of the buffer (its tree and the files it needs, sent by the bridge), so the window does not freeze. Reading and editing the tree always run in the owner, and are fast.

## 4. The API

Tool names and arguments are a first proposal. Every tool takes a `document` (an id returned by `list_documents` or `open_document`, or a file path). Content passed in or out has a `format`:

- `texmacs` (the `.tm` syntax of a snippet; exact);
- `stree` (the Scheme form; exact);
- `latex` (a LaTeX snippet; converted; good for formulas);
- `markdown` (a snippet; converted; lossy for general documents);
- `text` (read only: the visible text, for reading cheaply).

### 4.1 Documents

| Tool | What it does |
|---|---|
| `list_documents` | the documents of all instances: id, file, title, style, modified, open in a window, owner, revision, agent mode |
| `open_document(path)` | opens a file (in the background, see 3.4), returns its id |
| `create_document(path, style)` | a new document |
| `save_document(document)` | saves through the owner |
| `close_document(document)` | closes it if it is not in a window and has no unsaved change |

### 4.2 Reading

| Tool | What it does |
|---|---|
| `get_outline(document)` | the sections, with their titles, labels and handles: the map of a document, cheap |
| `read(document, node?, format, max_size?)` | the content of the document or of a node, with handles for its children and the revision; long content is cut with handles to continue |
| `find(document, query)` | nodes by text, by tag (`theorem`, `equation`), by label, or by section title; returns handles with a short context |
| `get_references(document)` | labels, references, citations, and the broken or duplicate ones |
| `get_changes(document, since_revision)` | what changed since a revision and by whom (the person, this agent, another agent): so that the agent sees the person's edits |

### 4.3 Editing

| Tool | What it does |
|---|---|
| `replace(document, node, content, format, expect)` | replaces a node; `expect` is the hash read with it |
| `insert(document, anchor, where, content, format)` | inserts before, after, or as the first or last child of a node |
| `delete(document, node, expect)` | removes a node |
| `edit_text(document, node, old, new, expect)` | replaces one occurrence of a string inside a paragraph, keeping its markup: the form models use best |
| `undo_agent(document, steps?)` | undoes the agent's last steps |
| `list_proposals(document)`, `withdraw_proposal(document, proposal)` | its pending proposals (mode propose) |

Each edit returns the new handles, the new revision, and whether it was applied or proposed.

### 4.4 Checking and viewing

| Tool | What it does |
|---|---|
| `check(document)` | typesets (in the worker) and returns the problems: undefined references and citations, duplicate labels, malformed markup (found by a scan of the tree, since the typesetter only draws it), missing images, messages of the converters and of BibTeX, each with a handle when it has a place |
| `render(document, page or node, dpi?)` | an image of a page (PDF of one page, rasterised by MuPDF in TeXmacs) or of a node (a formula, a figure) |
| `export(document, format, path)` | PDF, LaTeX, HTML, Markdown, through the converters |

### 4.5 Resources and notifications

Each document is also an MCP resource (`texmacs://document/<id>`) which the agent can subscribe to; the endpoint sends `notifications/resources/updated` when the person changes it, so an agent waiting for the person does not have to poll.

### 4.6 What is not in the API

- no evaluation of Scheme or of any code, nor plugin sessions (later, if ever, behind an explicit setting and per document);
- no access to the person's preferences, files outside the documents, or the network.

## 5. Security

- The endpoint is **off by default**. A preference "Allow agents" (off, ask, on) enables it; with "ask", the first connection of a session shows a dialog naming the agent, and the person allows it for that session.
- Local only (Unix socket 0600, or 127.0.0.1 with the token); the token is in a file only the user can read.
- Optional limits: a list of folders the agent may open; read-only for all documents.
- No code execution (4.6); export writes only where the person allows.

## 6. Open questions

- **The bridge, or MCP inside TeXmacs directly?** The bridge is needed for stdio and to start a worker. A client which speaks MCP over HTTP could talk to the endpoint itself, if the endpoint also spoke HTTP; worth it?
- **Background buffers in the person's TeXmacs** (3.4, case 2) are invisible to them: should they show in Go > Hidden, with the agent's name?
- **Proposals saved in the file** (3.7): acceptable, or keep pending proposals outside the document (in the session) and show them only on screen?
- **The default modes**: propose for open documents, direct for closed ones?
- **What the model reads**: `text` and `markdown` are cheap but lossy; `texmacs` is exact but long. Is a compact exact form needed?
- **Several agents** on one document: separate authors and handles suffice? Locks of sections?
- **The worker's snapshot** (3.8): a check on a snapshot can lag behind the document; acceptable?
- **Live documents of the server**: the endpoint makes them unnecessary on one machine; on several machines, a worker could join a live document as a participant (later).

## 7. Steps

1. **Read-only, one instance**: the endpoint in TeXmacs (Qt and Vue headless first), discovery, the bridge; `list_documents`, `open_document`, `get_outline`, `read`, `find`, `get_references`. Usable already by an agent to read papers.
2. **Editing**: revisions, handles, `replace`, `insert`, `delete`, `edit_text`; authors, undo steps, `undo_agent`, presence; direct mode only.
3. **Proposals and modes**: the propose mode and its tools; the menu of modes; the selection fix.
4. **The worker**: headless worker, ownership of documents across instances, `check`, `render`, `export`; Cocoa headless.
5. **Notifications** and `get_changes`.

Each step is usable on its own and comes with its tests (a test client in the test suites, with a headless TeXmacs).
