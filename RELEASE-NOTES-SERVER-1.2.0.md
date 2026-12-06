# Neonmem Server 1.2.0

Released 2026-12-07 · [1.1.2 notes](RELEASE-NOTES-SERVER-1.1.2.md) · [Operations guide](docs/server/OPERATIONS.md)

Brains, the MCP tool and the HTTP API stay compatible with 1.1.x. The agent API has new endpoints, listed below.

## Added

- A local model that runs in Java: gpt-oss-20b (Apache-2.0, MXFP4, 12.1 GB) runs inside the server process, with no native library and no separate executable. Put `gpt-oss-20b-MXFP4.gguf` in the `models` folder (`neonmem.models.dir`). When the file is there, it is the default local model. It needs about 16 GB of free memory. The server uses at most one thread fewer than the machine's physical cores.
- Agent turns stream the model's reasoning as `thinking` events, separate from the answer.
- The model's instructions are read once and saved on disk under `<data dir>/agent/model-state/`, so after a restart the first answer starts in seconds instead of minutes.
- Speculative decoding: the model checks several drafted tokens in one step, with the drafts taken from the conversation and from the files the agent read. The output is the same as without drafting. Rewriting an existing file is up to 47% faster.
- `POST /api/agent/prepare` loads the model and reads the instructions before the first question.
- Connect another model by its key: `POST /api/agent/models` and `DELETE /api/agent/models/{id}`. Keys are stored sealed in `connected-models.enc`.
- The agent records what a turn settled as typed memories:
  - a numbered plan written while writing is on hold becomes a plan;
  - the go-ahead becomes a decision naming what was approved;
  - a request that states a choice (for example "keep the items in a dict instead of the list") becomes a decision.

  `neonmem_plans` returns the newest three plans from the last 14 days, with their steps.
- The log shows where each turn's time goes, and names each model call with its prompt tokens, reused tokens, and drafted and accepted tokens.

## Changed

- Local models: gpt-oss only. The Qwen coder models are no longer listed.
- `bin/neonmem.bat` and `bin/neonmem.sh` cap the heap at 3 GB (`-Xmx3g`) and return unused heap while idle. Set `JAVA_OPTS=-Xmx6g` to raise the cap.
- The launchers start Java with `-XX:LoopUnrollLimit=0`. Without it, the JIT never finishes compiling the model's vector kernels and keeps two to three cores busy while the server is idle. The local model is withheld when the flag is missing.
- The reviewer's verdict and the repair of an existing file are answered without reasoning first. The reviewer's step went from 15–28 s to 6–8 s per turn.

## Fixed

- "create simple java hello world" answered in text. A create request named by language or kind of code now writes the file.
- Repair rewrote files that the task only mentioned. It now repairs only the files the task asks to produce.
- A repair could replace a file with a copy of another one and lose its functions or routes. A write that drops definitions is now refused unless the task asks to remove, rename, replace or rewrite them.
- The reviewer ran on turns that wrote nothing, such as questions and plans under a hold. A question turn went from 224 s to 61 s.
- gpt-oss tool calls with arguments wrapped twice (`{name, arguments}`) arrived without a path.
- Idle CPU: the worker threads waited by spinning on Windows. They now park.

## Verified

- Every module's tests.
- The release test on the Windows distribution.
- The beta run on the Neonmem Workspace with gpt-oss: 20 of 20 turns passed, and all 7 projects work.
