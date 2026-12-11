# Neonmem Server 1.3.4

Released 2026-12-11 · [1.3.3 notes](RELEASE-NOTES-SERVER-1.3.3.md) · [Operations guide](docs/server/OPERATIONS.md) · [Claude Code](docs/server/CLAUDE-CODE.md)

Brains, the HTTP API and the MCP actions stay compatible with 1.3.3. Nothing has to be rewritten.

Found by a test of ten agents writing to one brain at the same time.

## Fixed

- A write could fail with `ConcurrentModificationException` while other agents wrote to the same brain at the same time (1 change in 200 with ten agents); a brain's memories, relations and imported passages are now read and written by one request at a time.
