# Neonmem Server

Project memory for AI coding agents, on your own server.

Neonmem Server is a self-hosted server that keeps each project's decisions, standing rules, dead ends and plans as a
typed memory graph. Agents ask it over MCP before they act and record what they settle. With Claude Code, a brain's
rules and lessons come into the session at the moment they apply. This repository hosts the published releases; the
website is [neonmem.com](https://neonmem.com).

![The Neonmem Server console with the dynasty shopfront-org: four brains, and the dynasty drawn as a tree](site/assets/server/v13-console.png)

## Products

| Product | What it is | Latest | Download |
|---|---|---|---|
| [Neonmem Server](https://neonmem.com/server/) | The memory server for a team: many brains in dynasties, roles per brain, agent tokens, an MCP endpoint for any agent, Claude Code hooks, a browser console and a command line | 1.3.1, December 8, 2026 | [Windows x64 with Java runtime](https://github.com/neonmem-lab/neonmem-app/releases/download/server-v1.3.1/neonmem-server-1.3.1-windows-x64.zip) · [portable, Java 25 or later](https://github.com/neonmem-lab/neonmem-app/releases/download/server-v1.3.1/neonmem-server-1.3.1.zip) |
| [Neonmem Workspace](https://neonmem.com/workspace/) | A desktop IDE whose agent runs on Neonmem Server; it ships a server and starts it when none is running | 1.6.0, December 7, 2026 | [Windows installer](https://github.com/neonmem-lab/neonmem-app/releases/download/v1.6.0/neonmem-workspace-1.6.0-Setup.exe) · [Windows portable](https://github.com/neonmem-lab/neonmem-app/releases/download/v1.6.0/neonmem-workspace-1.6.0-portable-win32-x64.zip) |
| [Neonmem SDK](https://neonmem.com/sdk/) | A memory file served to one agent over MCP, with a command line for building it | 0.1.0, October 25, 2026 | [Windows x64](https://github.com/neonmem-lab/neonmem-app/releases/download/sdk-v0.1.0/neonmem-sdk-0.1.0-win32-x64.zip) |

All three read and write the same `.neonmem` cartridge, so a memory moves between them as a file.

For release notes, see the [releases page](https://github.com/neonmem-lab/neonmem-app/releases). Server documentation:
the [operations guide](docs/server/OPERATIONS.md), [Claude Code with a brain](docs/server/CLAUDE-CODE.md), the
[CLI reference](docs/server/CLI.md) and the [retrieval results](docs/server/LONGMEMEVAL.md).

## The Neonmem cartridge

A `.neonmem` cartridge is a single-file binary memory store with built-in vector storage. It is little-endian,
page-aligned to 4096 bytes, and begins with a 64-byte header (magic `ARIN`) followed by a section index. The sections
are:

- **Nodes.** Fixed-size 128-byte records. Each node holds a type, a tier, flags, a created and a last-accessed
  timestamp, a confidence and a relevance score, an access count, an edge count, an offset into the string table for
  its text, and an index into the vector store. The node types are observation, question, hypothesis, debate,
  conclusion, resolution (decision), rule, dead end, plan and procedure.
- **Edges.** Typed directed relationships between nodes: led-to, blocked-by, supports, contradicts, part-of and
  others. A node stores its first edges inline, with an overflow table for high-degree nodes.
- **Vector store.** One embedding per node, int8-quantised with a per-vector `f32` scale; a value is recovered as
  `v = q · scale`. The vectors are L2-normalised, so cosine similarity is a dot product.
- **String table.** Node text, LZ4-compressed.
- **Footer.** A per-section CRC32 and a content hash.

### Layers

Every node lives in one of three tiers: reflex (rules and invariants that always apply), short-term (the current
effort) and long-term (retained across sessions).

### Lifecycle

Capture, store, recall, reason, consolidate. A turn of work is split into sentences; each is classified into a node
type and scored, and those above the salience threshold are written as typed nodes with an embedding vector. A query
is matched against the memories, and PRISM relaxes the local graph into an answer, the dead ends to avoid and the rules
that apply. Items move between tiers as they prove durable.

## Mechanics

### Embeddings

Text is embedded with the IBM Granite Embedding 30M English model. A string is tokenised by a byte-level BPE
tokeniser that reads the model's own `tokenizer.json`, passed through one forward pass, and the last hidden state at
the CLS position is L2-normalised to a 384-dimensional unit vector. The same model runs at write and at read time.

### Recall

A question is ranked against the memories by meaning (cosine over centred vectors) and by words (BM25), and the two
rankings are fused by reciprocal rank, with one place each kept for the best match of either. A question about a time
window, such as "two weeks ago", is ranked among the memories of that window.

### Energy-based capture

Each candidate sentence is scored by an energy-like salience:

```
novelty  = 1 − max cosine similarity to existing memory
L        = novelty · (h_type[t] + h_base) + relief
salience = sigmoid(β · L) · L
store if salience ≥ E_WRITE
```

`h_type[t]` weights the node type, `h_base` combines the importance and specificity of the text, and `relief`
rewards a resolution that closes an open thread already in memory. Novelty suppresses restating what is known; a plan
is a forward-looking commitment and has a novelty floor, so it is kept when it relates to existing memory.

### PRISM: reasoning through the graph

Recall answers what is stored; PRISM reasons over how the stored items relate. It is based on Hopfield/Ising
energy-based associative memory. For a query, the best-ranked memories anchor a subgraph of their neighbourhood. The
subgraph's edges define a coupling matrix `J` (supporting edges attract, contradicting and blocking edges repel) and
node types define a field bias `h`. The unit states relax by `a ← sigmoid(β · (J·a + h))` until they settle, and the
result is read out as attractors (the answer), repelled regions (dead ends to avoid) and active constraints (rules).

## Licence

Free for personal, hobby, research, educational and nonprofit use under the
[PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use requires a licence; see [COMMERCIAL.md](COMMERCIAL.md).
