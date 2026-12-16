# Operating a Neonmem server

How to run, secure, back up and recover a Neonmem server. Everything here is configured in
`application.properties` — the packaged one, overridden by `config/application.properties` in the working
directory, by environment variables (`NEONMEM_DATA_DIR` for `neonmem.data-dir`) and by `-D` system properties.

## Running it

The server ships the way an application server does: a zip to unpack, with start scripts, a `config` folder and
the application. No installer, and no executable of this project's.

```
neonmem-server-<version>/
  bin/neonmem.bat, bin/neonmem.sh     start it
  bin/add-user.bat, bin/add-user.sh   create an account, or set a password (docs/CLI.md, section 10)
  bin/neonmem-cli.bat, .sh            the command line (docs/CLI.md)
  bin/client/neonmem-cli.jar          the same command line, for other machines (Java 17+)
  config/application.properties       your settings, each one described there
  app/                                the application
  runtime/                            a Java runtime, in the platform zip only
  docs/OPERATIONS.md                  this guide
  docs/CLI.md                         the command line
  data/                               made on first start: brains, accounts, certificate, backups
```

```
bin\neonmem.bat          (Windows)
bin/neonmem.sh           (Linux, macOS)
```

The scripts run from the server's folder wherever they are started from, so a relative `data` or `config` path
means the one beside `bin`. They use `runtime/` when it is there, otherwise `JAVA_HOME`, otherwise `java` on the
PATH, always with `--add-modules jdk.incubator.vector`: without it vector arithmetic runs scalar, about five
times slower, and the server says so at startup and in `/api/ready` (`vectorMath`). Extra JVM options go in
`JAVA_OPTS`.

Two zips are built:

| Zip | Needs |
|---|---|
| `neonmem-server-<version>.zip` | Java 25 or later, from `JAVA_HOME` or the PATH; any OS |
| `neonmem-server-<version>-windows-x64.zip` | nothing: it carries a 99 MB runtime made by `jlink` |

Checked on 2026-11-26 from a fresh unzip of each: the platform zip with no Java on the PATH ran its own runtime
(one `java` process, signed by the JDK vendor); the portable zip ran the `JAVA_HOME` JDK, through `neonmem.bat` and
through `neonmem.sh`; both reported SIMD vector maths, loaded the embedder and wrote `data` beside `bin`.

| Port | What |
|---|---|
| 7700 | HTTP: the console, the REST and management APIs, MCP, the native vector wire |
| 7443 | the same over HTTPS, TLS 1.3 and 1.2 |

`GET /api/health` answers when the process is up; `GET /api/ready` when it can serve (brains open, embedder
state, vector maths). Neither needs a session.

**The server makes no network connection of its own.** Checked on 2026-11-26: after startup, the server process
held its two listening sockets and nothing else. A local embedder is read from disk; nothing is fetched, and
nothing is reported anywhere. The one outbound connection the server can make is to an embedding service, and
only when `neonmem.embedding.provider=http` names one. (An earlier desktop build was quarantined by endpoint
protection for exactly this: an unsigned binary that spawned itself and called out at startup. The server does
neither.)

## Embedders

An embedder turns text into vectors, so that a question finds a memory phrased in other words. The server
distribution does not contain one: models are packaged, licensed and installed separately, and the server
runs without one.

| `neonmem.embedding.provider` | What the server does |
|---|---|
| `auto` (default) | uses `embedders/<neonmem.embedding.model>` when it is there, and otherwise runs as `none` |
| `none` | ranks memories by their words (BM25); importing documents is refused |
| `local` | loads `embedders/<neonmem.embedding.model>`, or the folder `neonmem.model-dir` names; fails if absent |
| `http` | calls the embedding service at `neonmem.embedding.http.url` |

`GET /api/ready` reports `embedder` as `loaded`, `none` (a mode) or `unavailable` (a provider is set and cannot
be loaded or reached, with `embedderReason`). A missing embedder is looked for again every minute, so one
installed while the server runs is picked up without a restart.

**Without an embedder**, `recall` and `ask` rank by the words a question shares with the memories, and an
answer says it was matched by words. On LongMemEval_S, the word ranking alone found the evidence session in the
first five for 94.3% of questions, against 97.6% with the default embedder. A memory phrased entirely in other
words than the question is not found. Documents are not imported: every imported passage is stored with its
vector.

**Installing the default embedder** (IBM Granite Embedding 30M English, 384 dimensions, Apache-2.0, 47 MB):

```
bin/model-install                                       # from the Neonmem releases
bin/model-install --file granite-embedding-30m-english.zip   # copied in, for a machine with no network
bin/model-install --url <mirror>/granite-embedding-30m-english.zip --sha256 <hex>
```

The package is checked against its SHA-256 before anything is unpacked (the catalog in the command pins it;
`--url` requires `--sha256`), and unpacks to `embedders/granite-embedding-30m-english`. Each embedder folder
holds the ONNX model, `tokenizer.json`, the model's `LICENSE`, and `embedder.json`, which says how the server
uses it (`pooling`, `dimension`, `queryPrefix`, `documentPrefix`). Inference uses at most
`neonmem.embedding.threads` CPU threads, half the cores by default.

**An embedding service** in the request shape Voyage AI and OpenAI share (`{"input": [...], "model": ...}`,
answered with `data[].embedding`):

```
neonmem.embedding.provider=http
neonmem.embedding.http.url=https://api.voyageai.com/v1/embeddings
neonmem.embedding.http.model=voyage-4
neonmem.embedding.http.input-type=true        # Voyage: sends input_type query or document
# the key is read from the environment variable named here (default NEONMEM_EMBEDDING_API_KEY)
neonmem.embedding.http.api-key-env=NEONMEM_EMBEDDING_API_KEY
```

Azure OpenAI takes its key in another header (`neonmem.embedding.http.auth-header=api-key`); a model that takes
its instruction in the text has `query-prefix` and `document-prefix`. Plain `http://` is accepted only for a
service on the same machine. The text of every memory and question is sent to that service.

**Changing embedder.** A brain records which model wrote its vectors and refuses vectors from another model or
of another dimension, so switching embedder does not mix two vector spaces in one brain. A brain written with
the old embedder is read by its words; re-embedding a brain is planned after 1.0.

## Git import

Off by default. `neonmem.git.allowed-hosts=github.com,gitlab.com` lets writers import a public repository from those
hosts: https only, no credentials in the URL, no non-standard port, a shallow clone without history, at most
`neonmem.git.max-mb` (200) MB. It is the only outbound connection the server can make, and only while hosts are listed.
A private repository is cloned on a workstation and uploaded as a folder.

Behind TLS interception (a proxy or antivirus that re-signs certificates), the JVM must trust the interceptor's
root: on Windows, start with `-Djavax.net.ssl.trustStoreType=Windows-ROOT` in `JAVA_OPTS`.

## What is in the data directory

| Path | What | In a server backup |
|---|---|---|
| `<brain>.neonmem` | the brain's cartridge | yes |
| `<brain>.neonmem.log` | writes since the last compaction | yes |
| `<brain>.neonmem.lock` | the writer lock while the brain is open | no |
| `process/<brain>.json` | settings, proposals, plasticity trace, the brain's vector space | yes |
| `dynasties.json` | the dynasties | yes |
| `identity.enc` | accounts, roles and token hashes, sealed with the master key | yes |
| `master.key` | the master key, unless it comes from `NEONMEM_MASTER_KEY` or `neonmem.master-key-file` | **never** |
| `audit.log` | who did what, as JSON lines | yes |
| `events/<brain>/<day>.jsonl` | the report layer's event log, kept 90 days | no |
| `uploads/`, `.incoming/` | files uploaded through the console | no |
| `tls/` | the generated certificate and key | no |
| `backups/` | backups, unless `neonmem.backup.dir` points elsewhere | — |
| `local-auth/key` | the CLI's local authentication key, new at every start, readable by the server's user only | no |

## TLS

On first start, with no certificate configured, the server makes a self-signed EC P-256 certificate for
`localhost`, this machine's name and the loopback addresses, valid 825 days, and keeps it in `<data>/tls`, the
private key readable only by the server's user. The log line names the file and its SHA-256 fingerprint, which
is what a client should check when it is told to trust the certificate.

To use your own certificate:

```properties
neonmem.tls.cert=/etc/neonmem/server.crt
neonmem.tls.key=/etc/neonmem/server.key
```

Both PEM. Once every client uses HTTPS, turn plain HTTP off:

```properties
quarkus.http.insecure-requests=disabled
```

`neonmem.tls.enabled=false` serves plain HTTP only. If a certificate cannot be made or read, the server says so
and starts on plain HTTP rather than not at all.

## Accounts and the master key

**The first admin.** A new server has no account and generates no password: nothing secret is written that a person
did not type. On the server's machine, as the user that runs it, `bin/add-user.sh` (`add-user.bat`) asks for a name
and password and writes the account; a running server sees it at its next request, without a restart. The same
command with an existing name sets that user's password, which is how a lost admin password is reset. The CLI on the
server's machine signs in as `$local`, a server admin, by proving it can read `data/local-auth/key`, and can create
accounts with `add-user` at its prompt. For automation, `neonmem.admin.initial-password` creates `admin` on first start;
it is hashed, never written out. Details and every option: [CLI.md](CLI.md), sections 1, 3 and 10.

Passwords are stored as PBKDF2-HMAC-SHA512 hashes, 210,000 iterations; agent tokens as SHA-256 hashes.

The accounts file is sealed with AES-256-GCM under the master key. Lose the key and the accounts cannot be opened
— the brains can, but nobody can sign in. So:

- In production, give the key from outside the data directory: `NEONMEM_MASTER_KEY` (base64, 32 bytes) or
  `neonmem.master-key-file`.
- Back the key up separately from the backups. A backup never contains it: a backup that carries the key that
  opens it protects nothing.

## Backup and restore

A backup is taken while the server runs. For each brain the cartridge and its log are copied together under the
brain's write lock, so the pair is consistent; nothing is compacted, so taking a backup changes nothing. Every
file is recorded in `manifest.json` with its SHA-256.

| | |
|---|---|
| Daily server backup | `neonmem.backup.at=04:00` (blank turns it off): every brain, the accounts, the dynasties, the audit log, the teams |
| Kept | `neonmem.backup.keep=7` server backups, and 7 per brain |
| Where | `neonmem.backup.dir`, default `<data>/backups`. **Point it at another disk.** |

By hand, from the CLI or `/manage`:

```
[neonmem@localhost:7700 /] :backup                                              # the whole server (server admin)
[neonmem@localhost:7700 /] /brain=payments:backup                               # one brain (its admin)
[neonmem@localhost:7700 /] ls backup                                            # list (server admin)
[neonmem@localhost:7700 /] /brain=payments:restore(backup=<id>)                 # put it back (its admin)
[neonmem@localhost:7700 /] /backup=<id>:restore(brain=payments,as=payments-old) # restore beside it (server admin)
```

From a scheduler: `bin/neonmem-cli.sh --command=":backup"`.

A restore checks every file against its SHA-256 and parses the cartridge before touching anything, and refuses a
damaged backup with the brain unchanged. Restoring over a brain first backs that brain up as it stands, so a
restore can be undone with the backup it reports as `safetyBackup`. A restore runs without a stop; a request
reading that brain at the moment it is swapped may fail once.

**Losing the whole server.** Install the server, put the master key back where it was configured, copy the
contents of a server backup's directory into an empty data directory (`brains/*` to the top level,
`process/`, `team/`, `identity.enc`, `dynasties.json`, `audit.log` as they are), and start it.

## Rate limits

| Setting | Default | Per |
|---|---|---|
| `neonmem.rate.per-minute` | 600 | signed-in person or agent token, across HTTP, MCP and the vector wire |
| `neonmem.rate.login-per-minute` | 10 | source address, for sign-in attempts |

Over the limit, HTTP answers 429 with `Retry-After` in seconds and the vector wire `RESOURCE_EXHAUSTED`. Limits are
token buckets held in memory, so a restart refills them. Behind a proxy every sign-in comes from the proxy's
address; limit sign-ins at the proxy as well. `0` turns a limit off.

## Chat capture

The Claude Code Stop hook sends each finished turn, the user's message and the agent's whole reply, to the brain the
agent's token belongs to. The brain keeps the decisions, rules and dead ends it finds in the turn, each with its date,
and drops the rest; the transcript is not stored. The reply is read from the transcript file when the server runs on the
developer's machine, and from the hook's `reply` field otherwise. A turn without words of the user's (a background task
finishing) is not sent. Captures run on one background thread, so the hook answers at once.

| Setting | Default | What |
|---|---|---|
| `neonmem.hooks.capture-turns` | true | `false` keeps the hooks and stops sending turns |

## Neonmem Team

A team of agents led by a person. Each seat has a name, a role, a model and a brain of its own, `<team>-<seat>`, a child
of the team's brain: a seat reads the team's memories and rules after its own, and its hooks apply the team's rules to
its calls. Team is off until a server admin turns it on in **Manage**; turning it off hides the Team tab again and keeps
its data.

- **Hire** a seat on the Team page, one of three ways ([How a seat runs](SEAT-MODES.md)): *Claude subscription* runs
  Claude Code on a person's computer, signed in with their Pro or Max plan, and the answer carries a connect command for
  its project folder ([Claude Code](CLAUDE-CODE.md#with-neonmem-team-one-command)); *Claude API* and *Our model* run
  the seat in this server and need an API key or our model in the console's Models section first. The seat's
  **Connect** button gives a new code; **Move** changes the way it runs and keeps its brain.
- **Tasks** are given on each seat's card and wait in its queue. A seat in this server starts the next one when it is
  free. A Claude Code seat takes it when its turn ends, at once while it waits on duty, or the moment it arrives when
  started with the channel. When its Claude stops on a usage limit or a lost sign-in, the room says so and offers
  *Move to our model*.
- **The room** lists what needs the lead: a question a seat ended its turn with, a call a rule stopped, what a seat
  recorded on purpose (to share with the team or keep in the seat), and a seat that never connected; then what happened
  since the lead's last visit.
- **Conversations**: each seat's sessions, read from its hooks, with secrets redacted.

| Setting | Default | What |
|---|---|---|
| `neonmem.team.enabled` | false | the state of a server that has never been switched; once an admin switches Team in Manage, that choice holds |
| Retention (Manage) | 90 days | how long saved conversations are kept |
| `neonmem.team.duty-wait-seconds` | 240 | how long an idle Claude Code seat's Stop hook waits for a task before one short "waiting" turn |
| `neonmem.team.duty-idle-minutes` | 60 | after this long without a task, a Claude Code seat goes off duty and its session may stop |
| `neonmem.team.push-grace-seconds` | 20 | a task pushed through a channel and not confirmed by then goes over the Stop hook |

| Path | What | In a server backup |
|---|---|---|
| `team/` | teams, seats, task queues, the room's state, the switch | yes |
| `team/conversations/<team>/<seat>/<session>.jsonl` | the saved conversations | no |

## Audit

`audit.log` records sign-ins, refusals, token issue and revocation, role changes, every write to a brain made
through the API, MCP or the vector wire, every management change with its address, merges, promotions and restores. One JSON object
per line, so it can be shipped to a log system as it is written.

## Packaging

`mvn -pl neonmem-server -am -Pdist package -DskipTests` builds both zips into `neonmem-server/target/dist`. The
runtime is made by `jlink` on the build machine, so the platform zip is for that machine's platform; a Linux or
macOS zip with a runtime is built on Linux or macOS. It holds only the modules the server uses, with the
vector-API flag built in.

**No native launcher.** `jpackage` makes one, and it was tried: on Windows its launcher is unsigned and starts
itself again as a child process — measured, with and without `--win-console` — and antivirus flagged it as
`IDP.Generic` within minutes of it being built, the same pattern endpoint protection quarantined an earlier
Neonmem build for. The scripts start the runtime's own `java`, which carries the JDK vendor's signature (Eclipse
Foundation, for the Temurin JDK used here) and is one process. What is unsigned is this project's jars; signing
them needs a code-signing certificate, which this project does not have yet, and is then done with `jarsigner`.

## Upgrading

Stop the server (it compacts nothing and loses nothing on a clean stop: the log is the journal), replace the
application, start it. The cartridge format is the contract between versions. Take a server backup first.
