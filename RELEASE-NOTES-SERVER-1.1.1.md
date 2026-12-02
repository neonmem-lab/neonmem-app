# Neonmem Server 1.1.1

Released 2026-12-02 · [1.1.0 notes](RELEASE-NOTES-SERVER-1.1.0.md) · [Operations guide](docs/server/OPERATIONS.md)

A maintenance release for Neonmem Workspace 1.5. Brains, the MCP tool and the HTTP API are unchanged.

## Added

- `turn-complete` reports the memories a turn was grounded on (`memoriesUsed`); the Workspace shows them under the answer.
- The agent can delete and rename files of the project (`delete_file`, `rename_file`). Both pass through the same write path as `write_file`, so every guard and the write hold apply.

## Changed

- A standing write hold ("do not change anything until I say") now also refuses `run_in_terminal`: a command can change files as well as a write can.

## Fixed

- The discovery file `~/.neonmem-workspace/server.json` is checked every minute and written again when it is missing. It had disappeared while the server ran, and the Workspace then fell back to its local agent.
