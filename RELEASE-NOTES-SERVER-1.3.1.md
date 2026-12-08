# Neonmem Server 1.3.1

Released 2026-12-08 · [1.3.0 notes](RELEASE-NOTES-SERVER-1.3.0.md) · [Operations guide](docs/server/OPERATIONS.md) · [Claude Code](docs/server/CLAUDE-CODE.md)

Brains, the HTTP API and the MCP actions stay compatible with 1.3.0.

## Fixed

- A brain's reports counted questions asked of its child brains as questions to itself. An `ask` searches each ancestor for its rules, and those searches were logged against the ancestor, which made a team brain look mostly unanswered. They are now logged as the ancestor's part of a question to the child, and the brain's reports and the console's summary leave them out.
- A `cmd:` condition matched words inside hyphenated names: a rule on `gh release` stopped `node gh-release.mjs`. In a command, a hyphen now joins a word.
