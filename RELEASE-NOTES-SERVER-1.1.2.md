# Neonmem Server 1.1.2

Released 2026-12-03 · [1.1.1 notes](RELEASE-NOTES-SERVER-1.1.1.md) · [Operations guide](docs/server/OPERATIONS.md)

A maintenance release. Brains, the MCP tool and the HTTP API are unchanged.

## Fixed

- On a Windows machine without the Microsoft Visual C++ Redistributable, the first turn on a local model failed with "No native library found ... Windows/x86_64", although `jllama.dll` was in place. llama.cpp imports `vcomp140.dll`, the OpenMP runtime, which comes with the Redistributable. The distribution now carries `vcomp140.dll` in `native/Windows/x86_64/` and loads it before llama.cpp when Windows has none; a machine that has the Redistributable keeps using its own.

## Verified

- An import scan of every native binary in the distribution: each DLL it imports is part of Windows or ships in the distribution.
- With the bundled `vcomp140.dll` forced, the 0.5B model loads and generates, and the process holds only the bundled copy.
