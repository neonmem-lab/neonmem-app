# Neonmem Server 1.0.0

Released 2026-11-27 · [Operations guide](docs/server/OPERATIONS.md) · [CLI reference](docs/server/CLI.md) · [Retrieval results](docs/server/LONGMEMEVAL.md)

Neonmem Server 1.0 is the first release of the Neonmem memory server: one process that holds many brains, serves
them to any agent over MCP, and is managed from a browser console, a management model shared by the console and the
HTTP API, and a command line. Brains are `.neonmem` cartridges, the same files Neonmem Workspace and the Neonmem SDK
read and write, so an existing memory is uploaded as it is.

From 1.0 on, the cartridge format, the MCP tool (`neonmem`), the management model's addresses and operations, and the
HTTP API under `/api` keep backward compatibility for every 1.x release.

## Highlights

### Dynasties

Brains form a tree: an organisation's brain, a team's under it, a project's under that. An agent working on the
project asks its own brain and is answered from the project first and then from each ancestor, every entry labelled
with the brain it came from. When the nearer brain holds a newer rule on the same subject as an older one further up,
the nearer rule is given and the older one is marked as overridden. The console's header switches between dynasties
and draws the chosen one as a tree; `/manage` and the CLI address the same tree.

### One MCP tool for any agent

Agents call one tool, `neonmem`. `action: ask` returns what bears on a question in four groups: standing rules, dead
ends (approaches already tried and why they failed), the record of decisions and resolutions, and passages from
imported documents. Each entry is given only when it clears a score floor, so a question with nothing relevant gets
nothing rather than the five nearest memories. `action: remember` records a decision, rule, dead end, plan or
observation. Claude Code and Claude Desktop connect through `NeonmemBridge.java`, a stdio bridge the server serves.

### A process layer

A brain changes between sessions with use. Decay lowers what is not recalled, plasticity strengthens memories
recalled together, consolidation merges near-duplicates, promotion turns an imported passage that keeps answering
questions into a memory, revision retires out-of-date memories and dead ends, and a nightly dreaming pass replays
answered questions. Each runs on a schedule with a dry run; every change that needs a decision is put to an admin
as a proposal.

### Embedders, separately installed

The distribution contains no model. `neonmem.embedding.provider` selects how text becomes vectors: `none` ranks
memories by their words (BM25), `local` runs an embedder from the `embedders/` folder in the server's process, and
`http` calls an embedding service in the request shape Voyage AI and OpenAI share. The default, `auto`, uses the
installed embedder when there is one. `bin/model-install` installs IBM Granite Embedding 30M English (47 MB,
Apache-2.0), checked against its SHA-256, and a running server picks it up within a minute.

### Operated like an application server

A zip with start scripts and an optional bundled Java runtime. One management model, addressed the same way from the
browser console, `/manage`, the HTTP API and `bin/neonmem-cli`, an interactive prompt modelled on the JBoss CLI that
signs in through local authentication on the server's machine. `bin/add-user` creates accounts; there is no default
password. Backup and restore while running, TLS 1.3 and 1.2, rate limits, an audit log.

### Measured retrieval

On LongMemEval_S (419 questions, retrieval only), the evidence session ranks in the first five for 97.6% of
questions, against 94.5% for plain cosine and 94.3% for BM25 with the same embedder. On LongMemEval_M, about 500
sessions per question, the results are mixed; [details and limits](docs/server/LONGMEMEVAL.md).

## Upgrading

This is the first release of the server. To bring a memory from Neonmem Workspace or the Neonmem SDK, upload its
`.neonmem` file: console, *Brains → Start from .neonmem files*, or `restore-file <brain> <file>` at the CLI. A brain
already on the server takes a newer copy of the same file with `merge <brain> --apply <file>`: identical memories
are recognised by id and kept once.

Agents that used the SDK's six tools (`neonmem_recall`, `neonmem_learn` and so on) can keep calling them; the server
lists one tool, `neonmem`, with `action: ask` in place of recall and inject, and `action: remember` with `kind` in
place of learn, dead end and rule.

A new server has no account. Create the first admin on the server's machine with `bin/add-user` (section 1 of
[CLI.md](docs/server/CLI.md)).

The embedder is a separate package. The server starts without one and ranks memories by their words; install the
default (IBM Granite Embedding 30M English, 47 MB, Apache-2.0) with `bin/model-install`, or point
`neonmem.embedding.provider=http` at an embedding service such as Voyage AI. Importing documents needs an
embedder. See "Embedders" in [OPERATIONS.md](docs/server/OPERATIONS.md).

## Added

### Server and accounts

- `server`: one process for many brains, each a `.neonmem` cartridge with an append log, opened on demand.
- `accounts`: users with per-brain roles, server admins, and agent tokens bound to one brain and capped by their
  issuer's current role.
- `accounts`: passwords stored as PBKDF2-HMAC-SHA512 (210,000 iterations); the accounts file sealed with AES-256-GCM
  under a master key from `NEONMEM_MASTER_KEY`, a key file, or `data/master.key`.
- `accounts`: `bin/add-user` creates an account or resets a password in the sealed file; a running server picks the
  change up at its next request.
- `accounts`: no generated first password; the first admin is made with `bin/add-user` or by the CLI on the server's
  machine.
- `audit`: every sign-in, write, grant, token and management operation recorded as JSON lines.

### Agents

- `mcp`: one tool, `neonmem`, with the actions `ask`, `remember`, `status`, `brief`, `plans` and `dump`; the earlier
  six tool names still answer.
- `mcp`: a stdio bridge for agents that start MCP servers as processes (Claude Code, Claude Desktop), served at
  `/download/NeonmemBridge.java`.
- `ask`: answers from the brain's lineage, child first, naming the brain each entry came from.

### Retrieval

- `retrieval`: centred dense ranking, BM25 fused by reciprocal rank, one slot for the best lexical match and one for
  the best dense match.
- `retrieval`: a question about a time window ("last week", "two weeks ago", "since … three weeks ago") ranked among
  that window's memories.
- `retrieval`: PRISM, a Hopfield relaxation over the typed experience graph, switchable per brain
  (`process=retrieval`).
- `retrieval`: answer floors: an entry is given only when it clears a centred and a raw score floor, or names a rare
  word of the question.

### Embedders

- `embedding`: `neonmem.embedding.provider` = `auto` (default), `none`, `local` or `http`.
- `embedding`: `none` mode: `recall` and `ask` rank by BM25 over the memories' words and say so in their note;
  importing documents is refused with what to install.
- `embedding`: `local` embedders in `embedders/<name>`, each with `embedder.json` (pooling, dimension, query and
  document prefixes); `neonmem.embedding.model` selects one, `neonmem.model-dir` names a folder elsewhere.
- `embedding`: `http` provider for Voyage AI, OpenAI, Azure OpenAI and compatible services: `input_type`, Bearer or
  custom-header keys read from an environment variable, query and document prefixes, https except for loopback.
- `model-install`: `bin/model-install` installs an embedder from the Neonmem releases, a mirror (`--url`, with
  `--sha256`) or a file (`--file`), checked against its SHA-256 before unpacking.
- `embedding`: a missing embedder is looked for again every minute; a brain written by another embedder is read by
  its words, and writes to it are refused.
- `api`: `/api/ready` reports `embedder` as `loaded`, `none` or `unavailable`, and the provider in `embedding`.

### Brains and documents

- `upload`: files and whole folders from the browser or the CLI, with their paths kept; PDF text extracted per page.
- `upload`: memories as JSON; `.neonmem` files merged in with a preview first, created from, or downloaded.
- `git`: import a public repository over https from hosts an admin lists in `neonmem.git.allowed-hosts`; off by
  default, shallow clone, no history, size cap.
- `dynasties`: brains in a tree, managed from the console, `/manage` and the CLI; the console's header switches
  between dynasties and draws the one chosen as a tree.

### Process layer

- `process`: decay, synaptic plasticity, consolidation of near-duplicates, promotion of an imported passage that keeps
  answering questions into a memory, revision of out-of-date memories and dead ends, and a nightly dreaming pass that
  replays answered questions.
- `process`: changes that need a decision become proposals an admin approves or rejects; a dry run of every
  operation.

### Console, management and CLI

- `console`: brains, members, tokens, users, audit, and per brain an overview, 3D brain view, brain map, graph
  view, memories, passages, upload, processes, reports, ask, and connection instructions per agent.
- `reports`: what a brain is asked, which questions it could not answer, who asks, and memory health.
- `management`: one resource tree for brains, processes, proposals, dynasties, backups and the server's settings,
  with the same addresses and operations in `/manage`, `POST /management` and the CLI.
- `cli`: `bin/neonmem-cli`, an interactive prompt modelled on the JBoss CLI (`connect`, `cd`, `ls`, operations, brain
  commands), scripts with `--command`, `--commands` and `--file`, and local authentication on the server's machine.
- `cli`: `bin/client/neonmem-cli.jar` and `/download/neonmem-cli.jar`, the same client for other machines.

### Operations

- `dist`: a zip with `bin/` scripts for Windows and Unix, `config/`, `docs/`; the Windows zip carries its own Java runtime
  and needs nothing installed.
- `backup`: a daily server backup and per-brain backups while running, verified by SHA-256 on restore, with the brain
  backed up as it stands before a restore.
- `tls`: HTTPS with a generated self-signed certificate, or one you configure; TLS 1.3 and 1.2.
- `rate limits`: per-address limits on requests and sign-ins.

## Fixed

Defects found before release, by the test suites, the release test and real brains:

- `ask`: an older rule in a project overrode a newer team rule on the same subject; it now overrides only when it is
  the same kind and newer, and is otherwise shown as contested.
- `ask`: the prettier rule, asked for by name, was cut by the score floors; a memory naming a rare word of the
  question passes.
- `retrieval`: a temporal question returned fewer than k memories, often none, because the window was applied after
  the top k were chosen.
- `retrieval`: answers phrased in other words than their question (preference questions) were outranked by documents
  sharing the question's generic words.
- `retrieval`: "since … three weeks ago" was read as the days around then, and "before today" as today.
- `reports`: questions answered by a document or by a parent brain were listed as unanswered.
- `mcp`: `remember` reported a decision back as `RESOLUTION`, the cartridge's type name.
- `console`: brain pages opened a hard-coded brain named "default" instead of the server's default brain.
- `console`: the brain and dynasty name fields were never validated by the browser (an invalid `pattern`).
- `console`: a brain page for a brain that does not exist threw from every tab; it now says so.
- `console`: a reader was offered the dynasty form, which needs admin.
- `accounts`: a new server did not see the first account written by `add-user` until it restarted.
- `dist`: `add-user` and the CLI printed the JVM's incubator-module warning before every command.
- `embedder`: each embedding session used one thread per core; several at once overloaded the machine.

## Removed

- Import from a folder on the server's own disk, in the UI, CLI and API: data reaches a brain by upload only.
- `data/initial-admin-password.txt`: the server no longer writes a generated password.

## Security

- The server makes no outbound connection unless git import is turned on for listed hosts.
- Local authentication answers only on a loopback connection and never sends the key; the challenge is single use
  and expires after 30 seconds.
- Agent tokens are stored as SHA-256 hashes and shown once.

## Known issues

- Preference questions on LongMemEval_S, turn level: recall@5 0.633 against 0.833 for plain cosine; see
  [LONGMEMEVAL.md](docs/server/LONGMEMEVAL.md).
- On LongMemEval_M (about 500 sessions per question), BM25 finds all the evidence more often than neonmem
  (recall_all@5 0.706 against 0.685 at session level), though neonmem finds an answer more often (0.900 against 0.883).
- The writer lock's heartbeat narrows but does not close the window in which it can overwrite a lock another process
  has just taken over; a steal needs the holder's heartbeat to be 10 seconds old first.
- A time-window question is filtered to the window: an answer outside the dates its wording implies is not returned.
- The self-signed certificate is not trusted by browsers or Java clients until you trust it or configure your own.
- Windows and Linux zips are built per platform; the portable zip needs Java 25 or later.
- The CLI has no tab completion or command history of its own.

**Full changelog**: the commit history of this repository up to `v1.0.0`.
