# Claude Code with a Neonmem brain

A brain on the server can serve as the project memory of Claude Code sessions. Two parts connect it:

- the `neonmem` MCP tool, which the agent calls to ask the brain and to record what it settled;
- hooks, which bring the brain's rules and lessons into the session at the moment they apply. Agents do not have to call them.

Both files are in `claude-code/` in the server folder. Each is a single Java file that runs with `java <file>`. They need JDK 11 or later, and the server's own `runtime/bin/java` works.

## With Neonmem Team: one command

When Team is on and the agent sits in a team seat, the Team page gives a connect code when the seat is hired, and the seat's **Connect** button gives a new one. Run the two commands it shows in the project folder:

```
curl -O http://server:7700/download/NeonmemConnect.java
java NeonmemConnect.java http://server:7700 K7QF-9XWD-3M
```

The code works once, for 15 minutes. The command:

- gives the seat a new token, which ends the seat's previous token;
- keeps the token in `~/.neonmem/seats/<server>_<team>-<seat>/token.txt`, outside the project, with the bridge and the session hook beside it;
- adds the `neonmem` server to the project's `.mcp.json` and the seat's hooks, its model and the approval of that server to `.claude/settings.local.json`; servers, hooks and permissions already there are kept;
- writes `.claude/neonmem-channel.json`, which starts the bridge as a channel that pushes the lead's tasks into the session;
- writes the project command `/neonmem-team` (`.claude/commands/neonmem-team.md`): the prompt that starts work and says, in the voice of the person who runs the seat, that the lead's tasks are theirs to do. Claude treats text that arrives through a hook or a channel as unverified, and without this it declines such tasks;
- in a git repository, adds these files to `.gitignore` when it created them, because they name this machine's paths;
- asks the seat's brain for its status with the new token.

Claude Code must be signed in with a Claude Pro or Max plan first (run `claude`, then `/login`, once). Then start work in the folder, one of two ways:

```
claude /neonmem-team
claude /neonmem-team --mcp-config .claude/neonmem-channel.json --dangerously-load-development-channels server:neonmem-channel
```

Only a session started with `/neonmem-team` waits for tasks. When you type anything else in it, the session is yours again: a waiting task is still handed over when your turn ends, but your turn is never held. Type `/neonmem-team` to hand the session back to the team.

The first takes each task when a turn ends. With nothing to do it waits on duty: the Stop hook holds the turn for up to 4 minutes, then the seat answers "waiting" in one short turn. After an hour without a task it goes off duty. The second also receives each task at once while idle, without waiting turns (Claude Code channels, a research preview; Claude Code asks once to confirm local development). Put `/neonmem-team` first: `--mcp-config` and the channel flag each take several values and would take the prompt as one of them.

The sections below describe the same set-up by hand.

## 1. An agent token

In the console, open **Agent tokens**, and create a token for the brain with the role **writer**. A reader token can ask and receive hooks but cannot record anything. Keep the token out of files that are committed.

## 2. The MCP tool

`.mcp.json` in the project folder:

```json
{
  "mcpServers": {
    "team-memory": {
      "command": "<server>/runtime/bin/java",
      "args": ["<server>/claude-code/NeonmemBridge.java", "http://localhost:7700/mcp/rpc"],
      "env": { "NEONMEM_TOKEN": "nmt_..." }
    }
  }
}
```

`NeonmemBridge.java` passes the agent's MCP messages to the server over HTTP. It reads the token from `NEONMEM_TOKEN`, so the token is not visible in the process list. It uses `/mcp/rpc`, because some endpoint-protection products answer requests to `/mcp` with an empty body.

## 3. The hooks

`claude-code/settings.json.example` holds the hook configuration. Copy its `hooks` section into `.claude/settings.json` of the project and replace `<server>` with the server folder.

- `SessionStart` and `PreCompact` run `NeonmemHook.java` as a command, because they can come before the MCP connection is up. It reads the token from `NEONMEM_TOKEN`, or from `token.txt` beside the file.
- `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `PostToolUseFailure` and `Stop` are `mcp_tool` hooks. They go through the MCP connection that is already open and start no process.

Each hook calls the tool's `hook` action. A server that does not answer costs the session nothing: the hook prints nothing.

## What the hooks do

| Event | What the brain does |
|---|---|
| Session start, resume, after a compaction | Gives the standing rules and the newest decisions and dead ends; after a compaction, also the files, commands and errors the session was working with |
| Before a compaction | Tells the summariser what to keep |
| The user's message | Points out a sentence that reads as a standing instruction, so the agent can record it |
| Before a tool call | Shows a rule whose `when` matches the call; stops the call if the rule says `confirm` (once) or `block` (every time) |
| After a failed call | Shows the recorded dead ends, procedures and fixes whose words match the error |
| End of a turn | Stops the reply once if it asserts a claim recorded as ruled out, or asks the user a question the brain already answers. Then sends the turn (the user's message and the reply) to the brain, which keeps the decisions, rules and dead ends in it and never stores the transcript. `neonmem.hooks.capture-turns=false` in `config/application.properties` turns this off |

## Rules that act

A rule or a dead end becomes active when it is recorded with `when` conditions:

```json
{ "action": "remember", "kind": "rule",
  "content": "Format with node tools/fmt.mjs; prettier rewrites every file.",
  "when": ["cmd:prettier !grep"], "level": "block" }
```

| Condition | Matches |
|---|---|
| `cmd:<words>` | a shell command that contains every word as a whole word; `!word` must not occur. Text the command only writes or prints is not matched: a heredoc into a file, the script of `node -e` or `python -c`, the arguments of `printf` and `echo`. |
| `path:<glob>` | a file read, written or edited; `!glob` excludes |
| `edit:<words>` | text written to a file |
| `error:<words>` | the output or error of a call |
| `prompt:<words>` | the user's message |
| `tool:<Name>` | a tool by name |
| `reply:<words>` | the agent's own reply asserts it (for a cause that was ruled out) |
| `always` | every session |

`a|b` means either word; `"git push"|"gh release"` means either phrase. Levels: `inform` shows the memory, `confirm` stops the action once, `block` stops it every time.

A rule that turns out wrong is taken back with `retract` (the brain keeps a record of what it said and why it was withdrawn). A memory stored under the wrong kind is stored again with `retype`.
