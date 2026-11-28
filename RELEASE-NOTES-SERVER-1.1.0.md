# Neonmem Server 1.1.0

Released 2026-11-28 · [Operations guide](docs/server/OPERATIONS.md) · [CLI reference](docs/server/CLI.md)

Neonmem Server 1.1 runs the coding agent. The agent that Neonmem Workspace ran in its own process now runs on the server:
the turn pipeline, its deterministic guards, local inference, and the project memory it grounds on. The Workspace is a
client of it, for agent turns and for its memory surfaces. Brains, the MCP tool and the HTTP API of 1.0 are unchanged.

## Highlights

### The agent runs on the server

A session opens against a brain and a workspace; each turn is grounded in the brain, answered through a tool loop, and
checked before it ends. File reads, writes and commands run on the client, in the user's workspace, through the same
approval prompts the editor shows. The server never reads the client's disk. Sessions and their history are kept under
`data/agent/` and survive a restart.

### Deterministic guards on every write

Ported from the Workspace and tested case for case: the file the task named wins over an invented one; comment-only
files and markup written into scripts are refused with the reason kept for the repair; Java files get the package their
directory implies and lose text after the last brace; imports the build cannot satisfy, calls their own declaration
cannot accept, methods called but never defined, and traversals that never terminate are repaired; the result is run,
and a repair is kept only if the program then runs.

### Local models in the server's process, and a model picker

Every `.gguf` file in `models/` is a model a session can use, run in-process by llama.cpp (java-llama.cpp 4.2.0, native
library loaded from `native/`, never unpacked to a temporary folder). Claude models and any OpenAI-compatible endpoint
are added in `config/models.json`. The default is Neonmem's own coder model, `qwen2.5-coder-7b-q4`, then the 1.5B. A
session picks its model when it opens and can switch between turns.

### The Workspace finds the server by itself

At start the server writes `~/.neonmem-workspace/server.json`: its loopback address and the path of its local-auth key,
never the key. The Workspace signs in by proving it can read the key, as `neonmem-cli` does. A project's existing memory
becomes its own brain on first use.

### Measured

On the packaged Workspace with the server and the 7B model, the six-project beta: 17 of 17 turns, 6 of 6 projects that
run, the same as the in-process agent it replaces.

## Added

### Agent

- `agent`: `/api/agent/sessions`, turns, long-poll events, tool requests and results, cancel, model switch.
- `agent`: the `neonmem` agent (default) and the `memory` agent (answers from the brain only).
- `agent`: grounding from the brain's `ask`; questions about the project's own history answered from memory, with the
  recorded verdict for "is it okay" and the recorded reason for "why did we".
- `agent`: a write hold that lasts across turns only when it says so ("until I say", "for now"); a plain "do not write"
  binds its own turn.
- `agent`: client tools `list_files` and `run_command` for the checks that need the workspace as a whole;
  `import_documents` and `web_search` offered when the client runs them.
- `agent`: `.neonmem-workspace/rules` from the client lead the agent's grounding.

### Models

- `models`: `LocalLlamaModel` (GGUF in-process), `AnthropicModel` (official SDK), `OpenAiCompatibleModel`.
- `models`: `GET /api/agent/models`, ours first; `neonmem.agent.default-model`.
- `models`: the fixed part of the prompt (instructions, tool descriptions) comes first, so llama.cpp reuses its
  computed state across turns.

### Workspace

- `workbench`: `/api/brains/{brain}/workbench/{tool}`: status, dump, plans, context, current project, inject,
  completion, recall, learn, rule, dead end and capture, in the shapes the Workspace's surfaces read.
- `discovery`: `~/.neonmem-workspace/server.json`, written at start and removed at a clean stop.

### Distribution

- `native/<OS>/<arch>`: the llama.cpp library per platform; the start scripts point the binding at it.
- `models/` with a README; `config/models.json.example`.
- The Windows runtime gains `jdk.crypto.mscapi`; the Windows scripts trust the Windows certificate store.

## Fixed

- `agent`: a call the model left without its final brace was read as the answer and the file was never written.
- `agent`: an explanation turn's "do not write any files" refused the next turn's fix.
- `workbench`: ghost text compared the server's fused recall score with the local engine's cosine threshold.
