# Neonmem Server 1.4.0

Released 2026-12-14 · [1.3.5 notes](RELEASE-NOTES-SERVER-1.3.5.md) · [Operations guide](docs/server/OPERATIONS.md#neonmem-team) · [Claude Code](docs/server/CLAUDE-CODE.md#with-neonmem-team-one-command)

Brains, the HTTP API and the MCP actions stay compatible with 1.3.5. Nothing has to be rewritten. Team is off until a server admin turns it on.

## Added

- Neonmem Team: a team of agents led by a person, in its own Team tab, turned on by a server admin in Manage.
- Each seat has a name, a role, a model and a brain of its own under the team's brain; the seat reads the team's memories and rules after its own.
- Hiring a seat gives a connect command; `NeonmemConnect.java` sets up the agent's project folder with a single-use code valid for 15 minutes.
- The room lists what needs the lead: a seat's question, a call a rule stopped, what a seat recorded to share with the team or keep in the seat, and a seat that never connected.
- "Since your last visit" counts the turns finished, the records, the shares and the stopped calls, per lead.
- Seat cards show the live state, the current task and what the seat recorded today; each seat's conversations are saved and readable on the page.
- Saved conversations are kept 90 days by default, set in Manage.
- A server backup holds the teams, the Team switch and the room.

## Fixed

- Secrets (API keys, tokens, private keys) are redacted from captured turns before the brain sees them.

## Changed

- The hooks of a brain in a dynasty apply the rules of its ancestors too, and its session brief lists their standing rules, marked with the brain they come from.
