# Neonmem Server 1.3.5

Released 2026-12-11 · [1.3.4 notes](RELEASE-NOTES-SERVER-1.3.4.md) · [Operations guide](docs/server/OPERATIONS.md) · [Claude Code](docs/server/CLAUDE-CODE.md)

Brains, the HTTP API and the MCP actions stay compatible with 1.3.4. Nothing has to be rewritten.

## Added

- The Claude Code Stop hook sends each finished turn, the user's message and the agent's reply, to the brain, which keeps the decisions, rules and dead ends in it with their dates; the transcript is not stored. Only an agent token that may write to the brain has its turns captured, and each capture is in the audit log.
- `neonmem.hooks.capture-turns=false` keeps the hooks and stops sending turns.
- The `hook` action takes `reply`, the agent's last message, for a server that cannot read the developer's transcript; `claude-code/settings.json.example` passes it.

## Changed

- Until 1.3.4 the hooks only asked the agent to record decisions itself; the accuracy measured on a year-long project (47/47, 80/80 and 80/80) is for a brain built from every turn, which the hooks now provide.
