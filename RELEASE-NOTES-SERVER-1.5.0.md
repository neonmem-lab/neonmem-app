# Neonmem Server 1.5.0

Released 2026-12-16 · [1.4.0 notes](RELEASE-NOTES-SERVER-1.4.0.md) · [How a seat runs](docs/server/SEAT-MODES.md) · [Claude Code](docs/server/CLAUDE-CODE.md#with-neonmem-team-one-command) · [Operations guide](docs/server/OPERATIONS.md#neonmem-team)

Brains, the HTTP API and the MCP actions stay compatible with 1.4.0. A Claude Code seat connected with 1.4.0 keeps working; run its connect command again to get the task queue's channel and the `/neonmem-team` start command.

## Added

- A Team seat runs one of three ways, picked when hiring and changed on its card: Claude subscription (Claude Code on a person's computer), Claude API, or our model in this server.
- The hire form says what each way needs first (Claude Code signed in; an API key; our model downloaded) and links to it; a way that is not ready cannot be picked.
- *Give task* works for every seat; each seat has a task queue shown on its card, with Cancel.
- A Claude Code seat takes the next task when its turn ends; with nothing to do it waits on duty, and goes off duty after an hour idle.
- With a channel (`claude /neonmem-team --mcp-config .claude/neonmem-channel.json --dangerously-load-development-channels server:neonmem-channel`) a task reaches an idle Claude Code session within milliseconds, without waiting turns.
- The connect command writes the project command `/neonmem-team`, which starts work and tells Claude the lead's tasks are the person's own.
- Only a Claude Code session started with `/neonmem-team` waits for tasks; typing anything else in it gives the session back to the person.
- When Claude Code stops on a usage limit, a billing error or a lost sign-in, the card and the room say so; *Move to our model* moves the seat into this server and gives its last task again.
- *Move* between the three ways keeps the seat's brain; moving to Claude Code gives a connect command.
- Console, Models: where local models compute, Make default, Download our model (resumable, checked), Connect Claude with an API key, other OpenAI-compatible services.
- Seats in this server: an agent session on one of the server's models with a work folder; a command waits until the lead allows it.
- A turn on Claude or another remote model that fails for any reason continues on our model and says which model did not answer and why; "Use our model for everyone now" in the console.
- Our model puts its weights on a Vulkan GPU when there is one (RTX 3060 Ti: 5.8 to 8.7 tokens per second).
- Settings: `neonmem.team.duty-wait-seconds`, `neonmem.team.duty-idle-minutes`, `neonmem.team.push-grace-seconds`, `neonmem.models.fallback`.

## Fixed

- `NeonmemHook.java` runs on Java 11 again, as documented; the build now compiles the three client files for Java 11.
- A server seat's turn that edits files without text says which files changed.
- A seat's card shows its last answer.

## Changed

- A task given to a busy seat in this server waits in its queue instead of being refused.
- The connect command prints both ways to start Claude Code, prompt first.
