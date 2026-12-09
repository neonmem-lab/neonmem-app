# Neonmem Server 1.3.2

Released 2026-12-09 · [1.3.1 notes](RELEASE-NOTES-SERVER-1.3.1.md) · [Operations guide](docs/server/OPERATIONS.md) · [Claude Code](docs/server/CLAUDE-CODE.md)

Brains, the HTTP API and the MCP actions stay compatible with 1.3.1.

Found by two tests whose answers exist only in a project's history: values made up and changed many times, replaced outright or by implication, refuted, retracted and reverted.

## Fixed

- The bundled runtime could not run `claude-code/NeonmemBridge.java` or `NeonmemHook.java`, as the Claude Code guide tells you to: it lacked `jdk.compiler`, so the session-start and pre-compaction hooks never ran on a runtime distribution.
- `remember` refused a changed value as a repeat of the old one ("the timeout is 7973 ms" after "1087 ms"), and kept the old value as the answer.
- A statement with a new value, worded unlike the one it replaces, was refused as a repeat.
- A newer statement that restates an older one with another value, or says what it replaces ("replaces", "supersedes", "instead of"), now retires the older one when it is written.
- On a subject whose value changed many times, the retired values took every place in `ask`'s answer and the current value was missing.
- Going back to an earlier value was refused as a repeat of the retired memory.
- `brief` and `plans` listed rules and decisions that a newer one had replaced.
- Several questions in one `ask` were answered as one; each is now answered on its own.
- At the end of a turn, a plain prohibition in the user's message ("do not change any file") made the agent reply a second time; only a standing instruction ("from now on", "never", "always") is asked about again.
- A sentence labelled by its writer ("Rule:", "Decision:", "Dead end:") is classified by the label; "a failed call" no longer makes a dead end.

## Changed

- In an `ask` answer, an older rule or decision is labelled as older when a newer entry on the same subject is in the same answer.
