# Neonmem Server 1.3.0

Released 2026-12-08 · [1.2.0 notes](RELEASE-NOTES-SERVER-1.2.0.md) · [Operations guide](docs/server/OPERATIONS.md) · [Claude Code](docs/server/CLAUDE-CODE.md)

Brains, the HTTP API and the existing MCP actions stay compatible with 1.2.0.

## Added

- Claude Code hooks over a brain. A brain can be the project memory of Claude Code sessions, with its rules and lessons shown at the moment they apply. The files are in `claude-code/`, and [docs/CLAUDE-CODE.md](docs/server/CLAUDE-CODE.md) sets them up.
  - At session start, on resume and after a compaction: the standing rules and the newest decisions and dead ends. After a compaction, also the files, commands and errors the session was working with.
  - Before a tool call: a rule whose `when` conditions match is shown, or the call is stopped once (`confirm`) or every time (`block`).
  - After a failed call: the recorded dead ends, procedures and fixes whose words match the error.
  - At the end of a turn: the reply is stopped once if it asserts a claim recorded as ruled out, or if it asks the user a question the brain already answers.
- `remember` takes `when` (the commands, paths, written text, errors, prompts or reply claims that bring a rule or dead end back) and `level` (`inform`, `confirm`, `block`).
- `retract` takes back a memory that turned out wrong. The brain keeps a record of what it said and why it was withdrawn.
- `retype` stores a memory again under the kind it should have had, with the same content.
- `claude-code/NeonmemBridge.java` connects agents that speak only stdio MCP to `/mcp/rpc`.

## Changed

- `ask` lists the project's record in the order of the ranking. Before, entries were sorted by their score after the floors, and inherited entries a nearer brain replaced came first.
- `ask` keeps the two best-ranked memories that fall below the floors, labelled "near match, check it applies". Before, they were dropped and the answer could be empty although the ranking had the right memory first.
- A memory a nearer brain holds word for word is no longer labelled as overriding the inherited one.
- `kind: auto` classifies a statement by its first sentence. An imported note that mentioned a failure further down was filed as a dead end.
- `remember` refuses a heading or a statement of fewer than four words.

## Fixed

- In the console's dark theme, links (brain names, Management) were drawn in the browser's default dark blue. They now use the console's accent colour.
- In a brain without an embedder, the associative ranking (PRISM) took the question only from its anchor memories. Each memory now gets its word score on the question.
- The lock check looked up the machine's name with a network call, which could hang where DNS is misconfigured. It now reads the name from the environment or `/etc/hostname`.

## Verified

- Every module's tests.
- The release test on the Windows distribution.
