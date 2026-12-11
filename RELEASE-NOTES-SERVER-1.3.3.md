# Neonmem Server 1.3.3

Released 2026-12-11 · [1.3.2 notes](RELEASE-NOTES-SERVER-1.3.2.md) · [Operations guide](docs/server/OPERATIONS.md) · [Claude Code](docs/server/CLAUDE-CODE.md)

Brains, the HTTP API and the MCP actions stay compatible with 1.3.2. Brains written by 1.3.2 are repaired when read; nothing has to be rewritten.

Found by a test of a year-long project of chat, ADRs, meeting notes, personal notes and region pages that disagree with each other, up to 112,000 chat turns.

## Added

- `remember` takes `at`, an ISO date or date-time, for a record written after the fact.
- `ask` widens a question with a renamed name ("X was renamed Y") and with codes the documents define ("DE (Germany)"), and says so in its answer.

## Fixed

- `remember` retired a decision when the same setting of another service or region was changed ("rate limit of zelust-api" against "of talsor-api", DE against US-NY).
- `remember` retired a decision when a later message repeated the same value in other words.
- Retirements written by 1.3.2 for those two reasons are ignored when a brain is read, so existing brains answer correctly without a rewrite.
- `ask` labelled the current entry older because another service's setting, or a repeat of the same value, was dated later.
- A decision recorded in chat stayed current after a later ADR or meeting decision changed it; `ask` now labels it older and includes the passage that changed it.
- An imported passage stayed current after a later decision in another document replaced or corrected it; the earlier passage is now labelled older and the later one is listed after it.
- A correction that names the old value to deny it ("is not `X`; that was wrong") was read as a repeat of `X`.
- Import merged two sentences whose value had changed as near duplicates, and kept only one value.
- Passages from a service's other settings filled the answer and pushed out the one that answered the question.
- Repeated confirmations of a value filled the answer and pushed out the decision that set it.
- A sentence starting with "It", "This" or "They" was captured and imported without the sentence it refers to.
- Uploading a folder of more than about 500 files was refused with an empty 400 response.

## Changed

- Imported passages carry their file, heading, date and status ("[0038.md › ADR-0038 › Decision (dated 2026-08-05, status Accepted)]").
- `ask` entries show their date, and older entries are listed after current ones.
- `ask` returns up to 8 passages (was 3): first those naming the asked thing and answering what was asked, then its other settings, then the rest.
- Repeats of a decision appear once, with "said N more times, last on DATE".
- Personal notes and proposals never mark a decision older; a decision, an accepted ADR, or a statement naming the value it replaces does.
- Questions in chat are no longer captured unless they are open ("should we ...", "Open question:").
