# How a seat runs: Claude subscription, Claude API, our model

Status: plan and record, 2026-12-15. Builds on TEAM-PLAN.md ("Communication", "Models for seats").

A Team seat is one agent with its own brain under the team brain. It can run in one of three ways. The lead picks one
when hiring and can switch later; the seat keeps its brain, its memory and its activity across a switch.

| | Claude subscription | Claude API | Our model |
|---|---|---|---|
| Where it runs | Claude Code on a person's computer | inside this server | inside this server |
| Pays | the person's Pro or Max plan | the API key's account, per token | nothing; the server's CPU and GPU |
| Before hiring | install Claude Code, run `claude`, sign in with the Pro or Max account | connect a key: Console, Models, Connect Claude | download our model: Console, Models |
| How it gets tasks | Stop hook between turns; a channel push when started with the channel flag | the server starts a turn | the server starts a turn |
| Its files | the project folder on that computer | a work folder on the server | a work folder on the server |
| When Claude does not answer | Claude Code stops; the card offers *Move to our model* | the turn continues on our model by itself | not applicable |

Why the subscription runs only inside Claude Code: a Pro or Max login is for Anthropic's own apps. The server never
calls Claude with it. The person runs Claude Code; the server is an MCP server and hooks that Claude Code is connected
to (TEAM-PLAN.md: "The server never connects in to an agent").

## Use cases

1. **A team on subscriptions.** Each developer runs Claude Code signed in with their plan and connects it as a seat.
   The lead gives tasks on the Team page; each reaches that session when its current turn ends, or at once with a
   channel. *Needs:* task delivery to Claude Code seats (missing), an on-duty mode so an idle session takes the next
   task (missing), a card that shows the queue (missing).
2. **A subscription runs out.** A seat hits its usage limit, or its login expires. Claude Code stops the turn and fires
   `StopFailure` (from 2.1.78; its output is ignored, so it cannot continue the turn). *Needs:* the card shows that the
   seat stopped and why; *Move to our model* moves the seat into the server with its task and brain (missing).
3. **A server seat on the Claude API.** Built 2026-12-15 (route b). Any failure moves the turn to our model
   (`Fallback`, built 2026-12-15).
4. **A server seat on our model.** Built 2026-12-15. Works offline. Weak at long tasks; strong enough for small edits
   (measured: a method added in 17 to 30 s on gpt-oss-20b with the GPU).
5. **Switching how a seat runs.** Subscription to server (the person leaves, the limit is reached), server to
   subscription (a hard task wants Claude), API to our model and back (a model switch, built). *Needs:* one control on
   the card with the three choices, each saying what it needs first (missing).
6. **Mixed team.** Some seats on subscriptions, some on our model doing small tasks and reviews. Works once 1 and 5
   exist.
7. **Nothing set up yet.** A new server with no model, no key and no seat. *Needs:* the hire form says what each choice
   needs and links to it, instead of failing after the click (missing).

## Delivery to a Claude Code seat

- **Between turns (all versions):** the seat's Stop hook (an `mcp_tool` hook on our bridge) asks the server for the
  seat's next task. If one waits, the answer is `{"decision": "block", "reason": "<the task>"}` and Claude goes on with
  it. Subagent stops never take tasks.
- **On duty (idle session):** with no task waiting, the Stop hook waits on the server for up to
  `neonmem.team.duty-wait-seconds` (240; under the 5-minute idle limit Claude Code applies to MCP calls). If a task
  arrives it is delivered at once. If none does, the hook answers *no task yet, reply "waiting"*, which costs one short
  turn per wait. After `neonmem.team.duty-idle-minutes` (60) of no tasks the seat goes off duty and stops looping;
  any prompt typed in Claude Code, or a channel push, starts it again. Cost per idle hour is measured below.
- **Channel push (research preview):** our bridge, started with `--channel` from `.claude/neonmem-channel.json`, is a
  stdio MCP server beside Claude Code, which is what a channel is. It declares `experimental: {"claude/channel": {}}` and pushes `notifications/claude/channel` with the task.
  Claude Code must be started with `--dangerously-load-development-channels server:neonmem-channel` while custom channels are
  not on Anthropic's allowlist; Pro and Max need no admin setting, Team and Enterprise need an owner to enable
  channels. A pushed task is marked delivered when Claude acknowledges it with the `task_started` action; one that was
  not acknowledged is delivered again by the Stop hook.

## Gaps closed in this round

| Gap | Fix |
|---|---|
| A task for a Claude Code seat is refused | One queue per seat; *Give task* works for every seat |
| An idle Claude Code session never takes a task | On-duty wait in the Stop hook; channel push |
| A usage limit or expired login is invisible | `StopFailure` hook; the card says the seat stopped and why |
| Moving a stopped seat to our model | *Move to our model* keeps the brain and re-gives the task |
| Hire form fails after the click when a prerequisite is missing | Three choices, each with what it needs and a link |
| A server seat busy with a turn refuses the next task | Tasks queue and run when the turn ends |

## Measurements (investigation of usefulness)

- **M1, delivery latency:** from *Give task* to the seat's first tool call, for a seat in a Stop-hook wait and for a
  seat between turns. Real interactive Claude Code (haiku) against a test server; `claude -p` ignores channels.
- **M2, idle cost:** tokens per idle hour on duty (from the stream's usage records), to decide whether on duty is the
  default.
- **M3, small-task quality by mode:** the same small coding tasks on our model and on Claude Code with a subscription;
  done or not, time, files right. Gives the lead a rule for which tasks to give our model.
- Results go in the section below.

## Results

Measured 2026-12-16 on a test server with Claude Code 2.1.335, interactive, in a pseudo-terminal, model haiku, signed
in with a subscription. Each task: create `noteN.txt` holding one marker line, then reply with the marker.

**M1, delivery latency.** Two tasks per way, the seat idle when each was given.

| Way | Delivered after *Give task* | Answered after *Give task* | File right |
|---|---|---|---|
| Channel (`claude /neonmem-team --mcp-config ... server:neonmem-channel`) | 10 to 12 ms | 4.1 to 11.5 s | 4 of 4 |
| Stop hook, on duty (`claude /neonmem-team`) | 9 to 10 ms | 6.6 to 15.1 s | 2 of 2 |

Delivery is not the cost; the model's turn is.

**M2, idle cost.** Five idle minutes per way. The duty wait was set to 60 s for the plain run to see several waits.

| Way | Turns while idle | Per turn |
|---|---|---|
| Stop hook, on duty | one "waiting" turn per duty wait | about 41,000 tokens read from the prompt cache, about 210 written, 5 out |
| Channel | none after the first | none |

With the default 240 s wait, an idle seat on duty takes 15 such turns an hour (about 620,000 cached tokens read) until
the 60-minute idle limit takes it off duty. Each turn also adds about 220 tokens to the session's context. Decision:
on duty stays the default because without it an idle session cannot take a task at all, and the connect command and
the card recommend the channel, which waits for free.

**M3, small tasks on our model.** The same two tasks on seat Ada (gpt-oss-20b in this server, GPU): answered in 47.8 s
and 49.3 s. Both replies were right. One file landed in `src/` instead of the folder's top. Claude Code (haiku): 4 to
15 s, 4 of 4 files in the right place. Rule for the lead: our model for small, exactly worded tasks that name the path;
Claude for anything that needs judgement. The Claude API way was not measured: the test server's key is not valid, so
its turns run on our model by the fallback, which is what M3 measured.

**Found by the live runs, fixed:**

1. Claude declined a task that arrived through the Stop hook, because it came from "admin" and not from the person at
   the keyboard. A vague start prompt gives the lead's tasks no standing. Fix: the connect command writes the project
   command `/neonmem-team`, whose text says, in the voice of the person who runs the seat, that the lead's tasks are
   theirs. With it, every task was done.
2. `--dangerously-load-development-channels` and `--mcp-config` each take several values; a start prompt after them
   was read as a channel name and Claude Code exited. The printed commands put the prompt first.
3. The connect command downloads the bridge from the server's own copy, which had not been updated: no channel mode.
   `ClientFilesTest` catches this; it now also compiles the three client files for Java 11, which found
   `NeonmemHook.java` needed Java 14 (switch rules, `StringBuilder.isEmpty`).
4. A bridge whose Claude Code had closed still held a 240 s wait on the server, took the next task and stranded it,
   and its recent poll made the next session's Stop hook skip the duty wait. Fix: a new Claude Code process
   (SessionStart at startup or resume) ends every channel wait opened before it; the bridge asks every 25 s instead
   of every 240 s and exits when Claude Code closes its input; a seat counts as having a channel for 60 s after the
   last ask.
5. The reason Claude stopped was read after the move to the server, when the new session had already replaced it;
   *Move* with *go on with its last task* now says why the earlier run stopped.
6. (found by the suite) The on-duty wait held every Stop, so a person working in the seat's Claude Code saw "running
   Stop hook" for up to 4 minutes after each answer. Only the session started with `/neonmem-team` waits on duty now;
   anything else typed in it hands the session back to the person (a channel's task, which arrives as a prompt that
   starts with `<channel `, does not).
