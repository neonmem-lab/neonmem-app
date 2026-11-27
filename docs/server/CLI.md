# Neonmem CLI

The command line for the Neonmem server: the same management model the console and `/manage` show, the brain
commands for uploads, recall and the process layer, and `add-user` for accounts. It is modelled on the JBoss
(WildFly) CLI: you start it, connect, and type commands at a prompt that shows the server and where you are.

- [1. Creating the first admin](#1-creating-the-first-admin)
- [2. Starting the CLI](#2-starting-the-cli)
- [3. Connecting and signing in](#3-connecting-and-signing-in)
- [4. The management model: `cd`, `ls`, `pwd`](#4-the-management-model-cd-ls-pwd)
- [5. Operations](#5-operations)
- [6. Brain commands](#6-brain-commands)
- [7. Scripts: `--command`, `--commands`, `--file`](#7-scripts---command---commands---file)
- [8. Options](#8-options)
- [9. Commands](#9-commands)
- [10. add-user](#10-add-user)

## 1. Creating the first admin

A new server has no account, and writes no password anywhere. Create the first admin on the server's machine,
as the operating-system user that runs the server:

```
$ bin/add-user.sh

Adding a user to the Neonmem server's accounts in /opt/neonmem/data/identity.enc

Username [admin] :
A password is at least 12 characters.
Password :
Re-enter Password :
Is 'admin' a server admin, who can create brains and users? (yes/no) [yes] :
Added user 'admin' (server admin) to /opt/neonmem/data/identity.enc.
A running server picks this up at its next request; sign in at the console or with bin/neonmem-cli.
```

On Windows the script is `bin\add-user.bat`. The server does not need to be stopped. Until an account exists, the
sign-in page and `/api/ready` say how to make one.

## 2. Starting the CLI

```
$ bin/neonmem-cli.sh
Neonmem CLI 1.0.0. Type help for the commands, quit to leave.
You are disconnected at the moment. Type connect to connect to the server.
[disconnected /] connect
Connected to localhost:7700 as $local (local authentication)
[neonmem@localhost:7700 /]
```

On Windows: `bin\neonmem-cli.bat`. `--connect` (or `-c`) connects at start-up. The CLI reads the installation's
`config/application.properties` for the port, so `connect` with no argument reaches this installation's server.

To leave, type `quit` (or `exit`). It signs out first:

```
[neonmem@localhost:7700 /] quit
```

From another machine, take the client from the server and run it with Java 17 or later:

```
$ curl -O http://neonmem.example.com:7700/download/neonmem-cli.jar
$ java -jar neonmem-cli.jar --connect --controller=neonmem.example.com:7700
Username: alice
Password:
Connected to neonmem.example.com:7700 as alice
[neonmem@neonmem.example.com:7700 /]
```

## 3. Connecting and signing in

`connect [<host:port>]` signs in once and keeps the session for every command after it.

**On the server's machine**, the CLI signs in without a password, as `$local`, a server admin. At every start the
server writes a random key to `data/local-auth/key`, readable only by the operating-system user that runs it. The CLI
asks the server for a one-time challenge and answers with an HMAC of it under that key, so the key itself never
leaves the file. Whoever can read the file can already read the server's data, so this grants nothing new. The
challenge is answered only on a loopback connection. Turn it off with `neonmem.local-auth.enabled=false`.

**Elsewhere**, or when the key file cannot be read, the CLI asks for a name and password, as JBoss falls back from
local authentication. `--user=<name>` with `NEONMEM_PASSWORD` in the environment signs in without asking, for scripts.

`disconnect` signs out and leaves you at the prompt. `whoami` says who the session is.

## 4. The management model: `cd`, `ls`, `pwd`

Everything the server manages is a node at an address made of `type=name` segments: `/brain=team`,
`/brain=team/process=consolidation`, `/dynasty=house`, `/backup=<id>`. `ls` lists what is under the current node,
`cd` moves, `pwd` prints where you are.

```
[neonmem@localhost:7700 /] ls
brain
dynasty
backup
[neonmem@localhost:7700 /] ls brain
handbook
payments
[neonmem@localhost:7700 /] cd brain=payments
[neonmem@localhost:7700 /brain=payments] ls -l
name                  payments
memories              412
edges                 2310
dynasty               org
lineage               payments -> handbook
embedding-model       granite-embedding-30m-english
[...]
[neonmem@localhost:7700 /brain=payments] cd ..
[neonmem@localhost:7700 /]
```

`ls <type>` lists the names of that type; `ls -l` lists the current node's attributes and their values. `cd /` goes
to the root, `cd ..` up one level.

## 5. Operations

An operation is `<address>:<operation>(<name>=<value>,...)`. The address is relative to the current node unless it
starts with `/`:

| Form | Means |
|---|---|
| `:read-resource` | the current node |
| `./process=consolidation:read-resource` | a node under the current one |
| `/brain=team:backup` | an absolute address |

```
[neonmem@localhost:7700 /brain=team] ./process=consolidation:write-attribute(name=at,value=02:30)
{
  "outcome": "success",
  "result": {
    "old": "03:00",
    "new": "02:30"
  }
}
```

A value with a comma, a space or a parenthesis goes in double quotes: `value="02:30, nightly"`. Every node answers
`read-resource`, `read-resource-description`, `read-attribute`, `read-children-types`, `read-children-names`,
`read-operation-names` and `read-operation-description`; `:read-operation-names` lists the rest, and
`:read-resource(recursive=true)` prints the whole model. A refused operation prints the server's reason:

```
[neonmem@localhost:7700 /] /brain=nope:read-resource
404: no such brain: nope
```

Common operations:

```
:backup                                              # every brain, the accounts and the dynasties (server admin)
/brain=payments:backup                               # one brain (its admin)
/brain=payments:restore(backup=<id>)                 # put it back; it is backed up as it stands first
/backup=<id>:restore(brain=payments,as=payments-old) # restore beside it (server admin)
/dynasty=house:add(root=team)                        # make a dynasty
/dynasty=house:add-member(brain=project,parent=team)
/brain=project:read-attribute(name=lineage)          # project -> team
```

## 6. Brain commands

These take the brain as their first argument. Inside a brain (`cd brain=payments`) the argument is left out:

```
[neonmem@localhost:7700 /] cd brain=payments
[neonmem@localhost:7700 /brain=payments] upload ./docs ./runbooks
Uploaded 14 files; importing...
{
  "state": "done",
  "files": 14,
  "pooled": 212,
  [...]
}
[neonmem@localhost:7700 /brain=payments] facts when are refunds batched
[neonmem@localhost:7700 /brain=payments] download ./payments.neonmem
Wrote 1838212 bytes to ./payments.neonmem
```

| Command | Does |
|---|---|
| `brains` | the brains you hold a role on |
| `status [<brain>]` | memories, passages, edges, sizes |
| `recall [<brain>] <question>` | the memories that answer it |
| `facts [<brain>] <question>` | the imported passages that answer it |
| `upload [<brain>] [--memories] [--max-memories N] <file-or-folder> ...` | import documents; folders keep their paths |
| `git [<brain>] <https-url> [<branch-or-tag>] [--memories]` | import a public repository from a host an admin allowed |
| `download [<brain>] <file.neonmem>` | the brain as one cartridge file |
| `restore-file [<brain>] <file.neonmem>` | create a brain as an exact copy of a cartridge |
| `merge [<brain>] [--create] [--apply] <file.neonmem> ...` | merge cartridges in; a preview unless `--apply` |
| `process [<brain>]` | process settings, recent runs, pending decisions |
| `ops` | the process operations and what each does |
| `run [<brain>] <op> [--dry-run]` | `consolidate`, `promote`, `link` or `compact` |
| `proposals [<brain>] [<status>]` | `pending`, `applied`, `rejected`, `stale`, `gone` |
| `approve [<brain>] <id>`, `reject [<brain>] <id>` | decide a proposal |
| `set [<brain>] <section.attribute=value> ...` | shorthand for `write-attribute`: `set consolidation.at=02:30` |

Output is the server's JSON, indented.

## 7. Scripts: `--command`, `--commands`, `--file`

```
$ bin/neonmem-cli.sh --command=":read-resource"
$ bin/neonmem-cli.sh --commands="cd brain=payments,status,run consolidate --dry-run"
$ bin/neonmem-cli.sh --file=nightly.cli --echo-command
```

A script connects on its first command that needs the server, signs in once for all of them, and stops at the first
command that fails, with exit status 1. In a file, one command per line; a line starting with `#` is a comment.
`--echo-command` prints each command with its prompt before its output. `--commands` splits on commas outside quotes
and parentheses, so `:read-resource(recursive=true,include-runtime=true)` stays one command.

From a machine other than the server's, scripts sign in with `--user` and the password in `NEONMEM_PASSWORD`:

```
$ NEONMEM_PASSWORD=... java -jar neonmem-cli.jar --controller=neonmem.example.com:7700 --user=ci \
    --command="/brain=payments:backup"
```

## 8. Options

| Option | |
|---|---|
| `-c`, `--connect` | connect at start-up |
| `--controller=<host:port>` | the server; `http://` or `https://` may be given. Default: this installation's port on localhost, else `localhost:7700` |
| `--user=<name>` | sign in as this person instead of by local authentication |
| `--password=<password>` | visible to other users of the machine in the process list; prefer the prompt or `NEONMEM_PASSWORD` |
| `--command=<command>` | run one command and exit |
| `--commands=<c1>,<c2>,...` | run these in order and exit |
| `--file=<path>` | run the commands in a file and exit |
| `--echo-command` | print each command with its prompt |
| `--home=<dir>` | the server installation, for its port and local key; set by `bin/neonmem-cli` |
| `--version`, `-h`, `--help` | |

Environment: `NEONMEM_URL` for the controller, `NEONMEM_USER`, `NEONMEM_PASSWORD`, and `NEONMEM_DATA_DIR` where the
data folder is not the configured one.

## 9. Commands

| Command | |
|---|---|
| `connect [<host:port>]` | sign in: locally on the server's machine, otherwise with a name and password |
| `disconnect` | sign out and stay in the CLI |
| `quit`, `exit` | sign out and leave |
| `cd <address>`, `ls [-l] [<type>\|<address>]`, `pwd` | move in the management model |
| `[<address>]:<operation>[(name=value,...)]` | run an operation |
| `whoami` | who the session is signed in as |
| `add-user <name> [--no-admin]` | create a person's account; asks for the password (needs a server admin) |
| `help [<command>]`, `version` | |

and the brain commands of section 6.

## 10. add-user

`bin/add-user.sh` (`add-user.bat` on Windows) writes an account into the server's sealed accounts file,
`data/identity.enc`, with the master key the server uses. It needs no running server, and a running server sees the
change at its next request.

```
add-user                                  interactive: asks for the name, the password twice, and the role
add-user <name> <password>                a server admin, no questions
add-user -u <name> -p <password> [--no-admin]
```

Given an existing name, it sets that user's password: this is also how a forgotten admin password is reset. A
password is at least 12 characters. A password given as an argument is visible to other users of the machine in the
process list and may stay in the shell's history; the interactive form shows it nowhere. User names are 1 to 64
letters, digits, dots, dashes, underscores or `@`.

`add-user` reads `config/application.properties` for `neonmem.data-dir` and `neonmem.master-key-file`, and the
`NEONMEM_DATA_DIR`, `NEONMEM_MASTER_KEY` and `NEONMEM_MASTER_KEY_FILE` environment variables, as the server does. Run
it as the operating-system user that owns the data folder.
