# Sliplane CLI: deploy containers, Postgres and S3 from your terminal

[![Sliplane CLI: deploy containers, Postgres and S3 from your terminal](docs/og-image.png)](https://spacecorps.github.io/Sliplane-Cli/)

[![Release](https://img.shields.io/github/v/release/SpaceCorps/Sliplane-Cli?color=blue&label=version)](https://github.com/SpaceCorps/Sliplane-Cli/releases/latest)
[![CI](https://github.com/SpaceCorps/Sliplane-Cli/actions/workflows/ci.yml/badge.svg)](https://github.com/SpaceCorps/Sliplane-Cli/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-online-success)](https://spacecorps.github.io/Sliplane-Cli/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Sliplane CLI** manages [Sliplane](https://sliplane.io) servers, services, PostgreSQL databases and S3 buckets from your terminal, or lets an AI agent do it. It is one native Rust binary and covers the whole Sliplane API (v0, OpenAPI spec 0.13.0).

[Install](#install) · [Quickstart](#get-started) · [Commands](#command-reference) · [Documentation](https://spacecorps.github.io/Sliplane-Cli/) · [AI agent guide](https://spacecorps.github.io/Sliplane-Cli/llms.txt)

## Install

macOS, Linux, and WSL:

```sh
curl -fsSL https://github.com/SpaceCorps/Sliplane-Cli/releases/latest/download/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://github.com/SpaceCorps/Sliplane-Cli/releases/latest/download/install.ps1 | iex
```

Open a new terminal and check it worked with `sliplane --version`. No admin rights needed: the installer downloads the binary for your platform, verifies its SHA-256 checksum, and puts it in `~/.sliplane-cli/bin` (Windows: `%LOCALAPPDATA%\sliplane-cli\bin`). To update, run `sliplane update` (`sliplane update --check` only tells you whether there is a newer release), or run the installer again.

<details>
<summary>Other ways to install, pin a version, or uninstall</summary>

**A specific version.** Pass it to the installer, or from a working install run `sliplane update --version v1.3.0` (it can also go back to an older release; plain `sliplane update` never does). Releases up to 1.2.0 have no `checksums.txt`, so neither will install them.

```sh
curl -fsSL https://github.com/SpaceCorps/Sliplane-Cli/releases/latest/download/install.sh | sh -s -- 1.3.0
```

```powershell
$env:SLIPLANE_VERSION = '1.3.0'; irm https://github.com/SpaceCorps/Sliplane-Cli/releases/latest/download/install.ps1 | iex
```

**Another directory.** Set `SLIPLANE_INSTALL_DIR` before running the installer. On Windows, `SLIPLANE_NO_PATH=1` leaves your PATH alone; on macOS and Linux the installer asks before it edits your shell profile (`--setup-path` says yes without asking, `--non-interactive` says no).

**By hand.** Download the archive for your platform from the [releases page](https://github.com/SpaceCorps/Sliplane-Cli/releases/latest), check it against `checksums.txt`, and put `sliplane` anywhere on your PATH. Release files are named `sliplane-vX.Y.Z-<target>.tar.gz` (`.zip` on Windows) for `aarch64-apple-darwin`, `x86_64-apple-darwin`, `x86_64-unknown-linux-musl`, `aarch64-unknown-linux-musl` and `x86_64-pc-windows-msvc`. You can also verify where a file came from with `gh attestation verify <file> --repo SpaceCorps/Sliplane-Cli`.

**From source.** `cargo install --git https://github.com/SpaceCorps/Sliplane-Cli --locked`

**Uninstall.** Run `sliplane accounts remove <name>` for each account (it deletes the stored key), then delete the install directory.

**Using the official `sliplane` CLI too?** Both are called `sliplane`. This installer uses its own directory and the two keep separate settings, but whichever directory comes first on your PATH wins. The installer tells you if another `sliplane` shadows this one.

</details>

## Install with your coding agent

Paste this into Claude Code, Codex, Cursor, or any other coding agent:

```text
Install the Sliplane CLI on my machine, not in a sandbox or container. On macOS, Linux or WSL run `curl -fsSL https://github.com/SpaceCorps/Sliplane-Cli/releases/latest/download/install.sh | sh`; on Windows run `irm https://github.com/SpaceCorps/Sliplane-Cli/releases/latest/download/install.ps1 | iex` in PowerShell. Make sure the install directory is on my PATH (the installer prints what to add if it isn't), confirm it works with `sliplane --version`, then run `sliplane agent-readme` and read it: it is the manual for driving this CLI. Do not ask me for my Sliplane API key or put it anywhere; tell me to run `sliplane login` myself in a terminal. If you can't run commands directly on my machine, don't install it anywhere else. Instead, give me step-by-step instructions for my OS and shell: what to paste into my terminal, how to add it to PATH, and how to check it worked.
```

## Get started

```sh
sliplane login                          # opens the API keys page; the key goes into your OS keystore
sliplane me -a default                  # who am I, and what can this key do?
sliplane projects list -a default
sliplane services list -a default
sliplane services logs --project-id prj_123 --service-id srv_abc -a default
```

Every command that talks to the API takes `--account` (`-a`). That is deliberate: a machine can hold keys for several Sliplane teams, and there is no default that could send a delete to the wrong one.

## Authentication

`sliplane login [name]` opens the API keys page in your browser, asks for the key without echoing it, checks it against the API, and stores it in the OS keystore (macOS Keychain, Windows DPAPI, Linux Secret Service). The name defaults to `default`. In CI or scripts, pipe the key in:

```sh
printf '%s' "$KEY" | sliplane login ci --api-key-stdin
```

## Scripting

Output is YAML. Add `--json` to any command for JSON. Errors go to stderr as a JSON envelope with a stable exit code (see [Machine-Readable Error Envelopes](#machine-readable-error-envelopes)), and the three commands that prompt (`login`, `accounts add`, `accounts remove`) refuse to when stdin is not a terminal and name the flag to use instead.

---

## Highlights

- ⚡ **Single Native Binary**: Written in Rust, with no .NET, Node.js or Python runtime to install.
- 🔐 **OS Keystore Integration**: API keys live in native OS vaults (macOS Keychain, Linux Secret Service / Keyutils, Windows DPAPI), never in a config file.
- 🌐 **Full 65-Endpoint API Coverage**: Complete command surface across compute servers, web services, managed PostgreSQL databases, S3 object storage buckets, and OAuth clients.
- 🤖 **AI Agent Native**: Machine-readable `--json` output, standardized error envelopes with stable exit codes, and explicit `llms.txt` agent guidance.
- 🛡️ **Safety Guardrails**: Strict account scoping protects multi-tenant setups; safeguards prevent accidental deletion of environment variables or secrets.

---

## Command Reference

Every command that accesses the API accepts `--account <name>` (short `-a <name>`).

Wherever a command takes `--project-id`, `--service-id`, `--server-id`, `--postgres-id` or `--bucket-id`, it also takes the resource's name: `--project`, `--service`, `--server`, `--postgres`, `--bucket` (each accepts a name or an id). `sliplane services logs --service web --since 10m -a work` works without looking anything up first. A name shared by two things is refused with their ids, never guessed.

### Identity & Authentication

| Command | Description |
|:---|:---|
| `sliplane login [name]` | Interactively authenticate with your API token and save it to the OS keystore |
| `sliplane me` | Query identity, organization and the token's scopes (e.g. `services:write`, `secrets:read`) |
| `sliplane version` | CLI version and the API spec it targets |
| `sliplane update [--check] [--version vX.Y.Z]` | Update this executable to the latest release (or the named one) after verifying its SHA-256 checksum. `--check` only reports. Needs no account; never runs by itself |
| `sliplane completion <shell>` | Shell completion script for bash, zsh, fish, powershell or elvish |
| `sliplane accounts list [--check]` | List configured accounts (pass `--check` to verify token validity) |
| `sliplane accounts test <name>` | Test credentials for a specific account |
| `sliplane accounts add <name>` | Manually add an account and API key to the keystore |
| `sliplane accounts remove <name>` | Remove an account and purge its key from the local keystore |

### Projects & Servers

| Command | Description |
|:---|:---|
| `sliplane projects list` | List all projects |
| `sliplane projects create --name <name>` | Create a new project |
| `sliplane projects update --project-id <id> --name <name>` | Rename a project |
| `sliplane projects delete --project-id <id>` | Delete an empty project |
| `sliplane servers list` | List all servers with instance sizes and locations |
| `sliplane servers get --server-id <id>` | Inspect server details and resource allocations |
| `sliplane servers create --name <n> --instance-type <t> --location <loc>` | Provision a new compute server |
| `sliplane servers rescale --server-id <id> --instance-type <t>` | Scale server instance size up |
| `sliplane servers rescale-disk --server-id <id> --disk-size <gb>` | Expand server storage volume disk size |
| `sliplane servers metrics --server-id <id> [--range 1h \| --from <ts> --to <ts>]` | Query CPU, memory and disk utilization metrics |
| `sliplane servers volumes --server-id <id>` | List attached persistent storage volumes |
| `sliplane servers rename-volume --server-id <id> --volume-id <v> --name <n>` | Rename a volume (services are not redeployed) |
| `sliplane servers autoscaling get --server-id <id>` | The autoscaling policy and its status, with the server's current tier and disk |
| `sliplane servers autoscaling set --server-id <id> [--cpu-threshold <%> --cpu-minutes <m>] [--memory-...] [--disk-...] [--max-instance-type <t>] [--max-disk-gb <gb>] [--dry-run]` | Turn rules on or change them; everything not named is kept. Limits are checked against the catalog and the current size first. See below |
| `sliplane servers autoscaling clear --server-id <id> [--dry-run]` | Turn every rule off; prints what it removed and an `undo` command |

### Services & Deployments

| Command | Description |
|:---|:---|
| `sliplane services list --project-id <id>` | List services within a project |
| `sliplane services get --project-id <p> --service-id <s>` | Fetch detailed service configuration |
| `sliplane services create --project-id <p> (--image <img> \| --repo <r>)` | Deploy a new container service. Docker Hub shorthand is expanded (`nginx` is `docker.io/library/nginx:latest`, `user/app` is `docker.io/user/app:latest`); a reference with a registry host is sent as written |
| `sliplane services update --project-id <p> --service-id <s>` | Update service deployment settings (see safeguards below) |
| `sliplane services deploy --project-id <p> --service-id <s> [--wait]` | Trigger immediate redeployment; `--wait` blocks until it succeeds or fails |
| `sliplane services logs --project-id <p> --service-id <s> [--since 30m] [--to <ts>]` | Read container logs (paginated, 500 lines per call) |
| `sliplane services logs --project-id <p> --service-id <s> --follow [--for 2m]` | Stream new log lines as they arrive (JSON Lines with `--json`) |
| `sliplane services pause / unpause` | Pause or resume container execution |
| `sliplane services set-env --project-id <p> --service-id <s> --key <k> --value <v>` | Safely set or update a single environment variable |
| `sliplane services delete-env --project-id <p> --service-id <s> --key <k>` | Remove a single environment variable |
| `sliplane services add-domain / remove-domain` | Configure custom domain routing |
| `sliplane services rotate-deploy-hook --project-id <p> --service-id <s>` | New deploy hook URL; the old one stops working immediately (needs `secrets:read`) |
| `sliplane services attach-volume --project-id <p> --service-id <s> --volume <id-or-name>:/path` | Mount a volume and redeploy |
| `sliplane services update-volume --project-id <p> --service-id <s> --volume-id <v> --mount-path /path` | Change a mount path and redeploy |
| `sliplane services detach-volume --project-id <p> --service-id <s> --volume-id <v>` | Unmount a volume and redeploy (the data is kept) |
| `sliplane services create\|update … --env-file <path> --secret-env-file <path>` | Read plain / secret variables from dotenv files (repeatable; also on `presets deploy`). `KEY=VALUE`, `#` comments, quotes, no interpolation; a bare `KEY` is an error. The command line wins over files. Values never reach argv or error messages |

### Presets (one-click apps)

The dashboard's catalog of ready-made services (Postgres, Redis, n8n, Grafana, and about 70 more). `list` and `show` need no account.

| Command | Description |
|:---|:---|
| `sliplane presets list [--search <text>] [--tag <tag>]` | List the catalog |
| `sliplane presets show <id>` | Image, ports, environment and volumes of one preset, secrets hidden |
| `sliplane presets deploy <id> --project-id <p> --server-id <s> [--name <n>] [--env K=V] [--secret-env K=V] [--private] [--dry-run] [--wait]` | Create a service from a preset with a fresh name, volume and password |

`presets deploy` prints the passwords it generated **once**: secret values cannot be read back from the API. Seven presets (`postgres`, `mongo`, `redis`, `mysql`, `mariadb`, `rabbitmq`, `ssh`) deploy on a public TCP port by default; pass `--private` to keep them off the internet, and `--dry-run` to see the exact request first.

### Managed PostgreSQL & Storage

| Command | Description |
|:---|:---|
| `sliplane postgres list` | List all managed PostgreSQL instances |
| `sliplane postgres get --postgres-id <id> [--show-secrets]` | Retrieve database details and connection endpoints; the password and URI read `<hidden>` unless `--show-secrets` is given |
| `sliplane postgres create --name <n> --instance-type <t> --region <r>` | Provision a managed PostgreSQL instance |
| `sliplane postgres update --postgres-id <id> --ip-allow <cidr>=<label>` | Update instance configuration or IP allowlist |
| `sliplane postgres rotate-credentials --postgres-id <id>` | Rotate database access password |
| `sliplane postgres slow-queries / top-queries` | Inspect query performance and call frequency |
| `sliplane postgres metrics --postgres-id <id> [--range 1h \| --from <ts> --to <ts>]` | CPU, memory, disk and connection history |
| `sliplane postgres logs --postgres-id <id> [--since 30m \| --since <rfc3339>] [--until <rfc3339>] [--limit <n>]` | Server logs of the last 24 hours; `--since` takes a duration or a timestamp |
| `sliplane postgres allowlist show --postgres-id <id> [--my-ip [--ipv4 \| --ipv6]]` | The IP allow list, and whether the database is `open`, `restricted` or `blocked`; `--my-ip` also says whether this machine's address is allowed |
| `sliplane postgres allowlist add --postgres-id <id> (<ip-or-cidr>... \| --my-ip [--ipv4 \| --ipv6]) [--description <text>]` | Allow addresses or ranges, keeping every other entry. `0.0.0.0/0` and `::/0` (the whole internet) need `--allow-open` |
| `sliplane postgres allowlist remove --postgres-id <id> (<ip-or-cidr-or-id>... \| --my-ip [--ipv4 \| --ipv6])` | Remove entries by address, range or rule id; refuses to remove the last one |
| `sliplane postgres allowlist clear --postgres-id <id>` | Remove every entry: the database then refuses all public connections. Prints what was removed and an `undo` command |
| `sliplane postgres restore --postgres-id <id> [--timestamp <rfc3339>]` | Restore into a new database; without `--timestamp`, to the latest restorable point |
| `sliplane postgres query --postgres-id <id> (--sql "<sql>" \| --file <path> \| --sql -) [--write] [--max-rows <n>] [--timeout 30s]` | Run SQL on the database and get the rows back as data (TLS, certificate verified, SCRAM). **Read-only unless `--write`.** Needs a key with `secrets:read`; see below |
| `sliplane postgres connect --postgres-id <id>` | Open `psql` (16 or newer) on the database; the credentials go in its environment, never its arguments |
| `sliplane postgres autoscaling get\|set\|clear --postgres-id <id> ...` | The same as `servers autoscaling`, for a database. A compute increase restarts Postgres |
| `sliplane buckets list` | List S3-compatible object storage buckets |
| `sliplane buckets create --name <n> --region <r>` | Create an S3 object storage bucket |
| `sliplane buckets keys --bucket-id <id>` | List S3 access keys |
| `sliplane buckets create-key --bucket-id <id> --name <label>` | Generate scoped S3 access key and secret |

### Files in a Bucket (S3)

Objects are reached over the S3 protocol with an **S3 key of their own**, not with the API key. `s3 connect` makes that key once per bucket and keeps it in the OS keystore; the other `s3` commands read it from there. The key pair is never printed, never put on a command line and never written to `config.yaml`, and the API key is never sent to the bucket's endpoint. Everything takes `--bucket <name>` or `--bucket-id <id>`.

| Command | Description |
|:---|:---|
| `sliplane s3 connect --bucket <name> [--timeout 60]` | Create an S3 key for the bucket, store it in the keystore, wait until it works. Reuses a stored key |
| `sliplane s3 ls --bucket <name> [--prefix <p>] [--recursive] [--limit N] [--token T]` | List files (key, size, lastModified, etag), folded at `/` unless `--recursive`. A truncated listing returns a `nextToken` |
| `sliplane s3 upload --bucket <name> --file <path> [--key <k>] [--content-type <mime>] [--force]` | Upload one file in a single request (up to 5 GiB). Refuses to replace an object without `--force` |
| `sliplane s3 download --bucket <name> --key <k> [--out <path> \| -] [--force]` | Download one file; `--out -` streams it to stdout. Refuses to replace a local file without `--force` |
| `sliplane s3 rm --bucket <name> --key <k> [--key <k2> ...]` | Delete files. Every key must exist or nothing is deleted. Asks nothing |
| `sliplane s3 disconnect --bucket <name>` | Forget the stored S3 key. This does **not** revoke it; `buckets delete-key` does |

### SSH Access & Pricing

| Command | Description |
|:---|:---|
| `sliplane ssh-keys list` | List your SSH public keys |
| `sliplane ssh-keys create --name <n> (--public-key <key> \| --public-key-file <path>) [--expires-at <rfc3339>]` | Register a public key (optionally self-deleting, 5 minutes to 30 days) |
| `sliplane ssh-keys delete --key-id <id>` | Delete a key (detach it from every service first) |
| `sliplane services ssh-keys --project-id <p> --service-id <s>` | List the keys attached to a service |
| `sliplane services attach-ssh-key --project-id <p> --service-id <s> --key-id <k>` | Attach a key; prints the host, port and username to connect with |
| `sliplane services detach-ssh-key --project-id <p> --service-id <s> --key-id <k>` | Detach a key |
| `sliplane services ssh --service <name> [--ttl 1h] [-- <command>...]` | Run a command on a service, or open a shell, over OpenSSH with a key that exists only for the session |
| `sliplane services tunnel --service <name> --local-port <n> --remote-port <n> [--for 30m] [--ttl 1h]` | Forward `127.0.0.1:<local>` to `localhost:<remote>` inside a service until interrupted (or `--for` elapses) |
| `sliplane pricing` | Standard prices for servers, Postgres and object storage (excl. tax) |

### Registry Credentials

| Command | Description |
|:---|:---|
| `sliplane credentials list \| get --credential-id <id>` | List registry credentials, or read one (the token is never returned) |
| `printf %s "$TOKEN" \| sliplane credentials create --name <n> --type <ghcr\|dockerhub\|dhi\|generic> --username <u> --token-stdin` | Store registry credentials with the token on stdin, out of argv and shell history. `--token <value>` still works but prints a warning. Refuses at once if stdin is a terminal with nothing piped |
| `sliplane credentials update \| delete --credential-id <id>` | Rename or delete credentials |

---

## Output Formats & AI Agent Readiness

Commands format stdout as clean YAML by default. Pass `--json` when parsing outputs with `jq`, Python, or LLM tool-calling loops:

```bash
# Parse status with jq
sliplane services get --project-id prj_123 --service-id srv_abc -a default --json | jq -r .status
```

### Machine-Readable Error Envelopes

Errors are output to `stderr` as structured envelopes with stable exit codes:

```json
{
  "code": "auth_required",
  "error": "Token expired or missing.",
  "remediation": "Run 'sliplane login default' to authenticate."
}
```

| Exit Code | Error Symbol | Handling Directive |
|:---|:---|:---|
| `0` | `ok` | Command succeeded |
| `1` | `error` | General failure; unclassified |
| `2` | `network` | Network connectivity failure; retry once |
| `3` | `auth_required` | Unauthenticated; surface remediation to user |
| `4` | `not_found` | Resource does not exist; do not retry |
| `5` | `rate_limited` | API rate limit reached; back off before retrying |
| `6` | `invalid_input` | Parameter schema validation failed |
| `7` | `no_account` | Requested account not configured in keystore |

### Agent Manuals

Inspect built-in agent guides directly from the CLI:

```bash
sliplane agent-readme          # Human-readable markdown guide
sliplane agent-readme --json   # Machine-readable rules and schemas
```

Point a project's coding agent at the manual with `sliplane agent init`. It writes a short section between `<!-- sliplane:begin -->` and `<!-- sliplane:end -->` markers into `AGENTS.md` (or `--file CLAUDE.md`) in the current directory: run `sliplane agent-readme`, always pass `--account`, never ask for an API key, use `--json` for machines. It needs no account or network, creates the file if it is missing, replaces its own section in place on a re-run and leaves everything outside the markers untouched, and refuses to write outside the current directory. `--print` shows the section and writes nothing.

```bash
sliplane agent init                       # AGENTS.md
sliplane agent init --file CLAUDE.md      # Claude Code
sliplane agent init --print               # show it, write nothing
```

For web-based LLMs and crawlers, refer to [llms.txt](https://spacecorps.github.io/Sliplane-Cli/llms.txt) and [llms-full.txt](https://spacecorps.github.io/Sliplane-Cli/llms-full.txt).

---

## Important Operational Behaviors

1. **Environment Variables (`--env` vs `--merge-env`)**:
   - Passing `--env` to `services update` replaces the entire environment array. The CLI warns and aborts if unmentioned variables would be dropped.
   - Use `--merge-env` to preserve unmentioned variables, or `--replace-env` if removal was intentional.
   - Use `services set-env` to change a single variable safely.
   - `--env-file` and `--secret-env-file` feed the same list, so every protection above applies to variables read from files.
2. **Preserving Secrets**:
   - In Sliplane, secret values are write-only and read back as empty strings. `--merge-env` safely retains existing secrets without exposing or overwriting them.
   - API keys have per-area permissions, and **Secrets: Read** is one of them. Without it *every* environment value and database password reads back empty, not only the secret ones, so `--merge-env` would overwrite plain variables with nothing. The CLI refuses that (`auth_required`) and points you to `services set-env` or a key with Secrets: Read. `sliplane me` lists a key's scopes, and `accounts add` / `accounts test` warn when `secrets:read` is missing.
3. **Carrying Over Deployments**:
   - `services update` automatically carries over existing deployment parameters (branch, Dockerfile path, build context, path filters) so they do not inadvertently revert to defaults.
4. **Volume Resolution**:
   - `--volume my-data:/data` automatically binds to an existing server volume named `my-data` rather than creating duplicates.
5. **Windows Shells**:
   - Run from PowerShell or `cmd.exe`. Avoid Git Bash / MSYS, which automatically rewrites Unix-style path arguments (`/health` &rarr; `C:/Program Files/Git/...`).
6. **SSH and Tunnels** (`services ssh`, `services tunnel`; need `ssh` and `ssh-keygen` from OpenSSH on `PATH`, and a read-write key):
   - Each run makes a throwaway ed25519 key, registers it with an expiry (`--ttl`, default 1 hour, the fallback if the process is killed), attaches it to the service, runs `ssh`, and then always detaches and deletes the key and removes the private key from disk. A cleanup step that fails is a `warning:` on stderr with the commands that finish the job.
   - `sliplane services ssh --service web -a work -- ls -la /app` runs non-interactively. stdout and stderr are the command's own, nothing of ours is added, and no terminal is allocated unless stdin is one. A non-zero remote status is exit code 1 with `remote exit status: N` in the error `detail`: the remote status is not passed through, because exit codes 1-7 are this CLI's.
   - Several words after `--` are run as given; a single word is a command line for the remote shell (`-- 'ls | head'`).
   - Host keys are trusted on first use and then checked: they live in `known_hosts` next to `config.yaml`, never in `~/.ssh`. A changed key stops the command and prints the `ssh-keygen -R` that forgets the old one.
   - The tunnel prints one `status: listening` object on stdout once the local port is up, then runs until it is interrupted (Ctrl-C, SIGTERM) or `--for` elapses. A hard kill (SIGKILL, or ending the process on Windows) cannot clean up; the key then expires on its own.
7. **Running SQL (`postgres query`)**:
   - It connects to the database itself, with the credentials the API returns (which `postgres get` hides unless `--show-secrets`), so the key needs **Secrets: Read** (without it the password reads back empty and the command says so). The connection is always TLS with the certificate checked against the host name (libpq's `verify-full`), logs in with SCRAM-SHA-256, and runs your SQL with the Simple Query protocol: several statements in one `--sql` run as one transaction, and each gets its own result.
   - **The session is read-only unless you pass `--write`.** A write without it fails with SQLSTATE `25006` and an error that says to add `--write`. This is a guard against accidents, not a sandbox: SQL can lift it (`BEGIN READ WRITE`), so the database role's privileges are the real boundary.
   - Rows are data: `columns` (name, Postgres type, OID) and `rows` as objects. `bool`, `int2/4/8`, `float4/8`, `json` and `jsonb` become JSON values, `NULL` is `null`, and everything else - `numeric` included, so no precision is lost - is the text Postgres prints. A repeated column name gets a distinct key (`a`, `a_2`) and a warning. At most `--max-rows` (1000) rows are kept per statement; `rowCount` still counts all of them and `truncated` says so. `--timeout` (30s) is also the server's `statement_timeout`.
   - When nothing answers, the error points at the IP allow list: `sliplane postgres allowlist add --my-ip`. The database password and connection string never reach stdout, stderr or an error.
8. **Autoscaling (`servers autoscaling`, `postgres autoscaling`)**:
   - A policy has up to three rules (CPU, memory, disk), each a threshold (10-95 %) held for a number of minutes (1-60), and two limits: `--max-instance-type` (CPU and memory grow compute one tier at a time, within the current CPU family) and `--max-disk-gb` (disk). Increases are at least 15 minutes apart and keep the billing cycle. They cost money, and a Postgres compute increase restarts the database.
   - The API replaces the whole policy on each write, so `set` reads it, applies only the flags you gave and sends all of it back. A rule that is off needs both its threshold and its minutes; `--no-cpu`, `--no-memory`, `--no-disk` turn one off; a `set` that would leave all of them off is refused in favour of `clear`.
   - Before anything is sent, the limits are checked: a catalog tier and a catalog disk size (servers 50-1000 GB, Postgres 10-1000 GB), above the current tier and disk, and present when a rule needs them. `GET /postgres/{id}` does not report the database's tier, so for Postgres the API itself refuses a tier limit that leaves no room to grow.
   - `--dry-run` prints the exact request and changes nothing. `clear` prints the removed policy and an `undo` command, and writes nothing when autoscaling is already off. `servers create` and `postgres create` do not take a policy: create first, then `autoscaling set`.

---

## Configuration & Environment Variables

| Variable | Description | Default |
|:---|:---|:---|
| `SLIPLANE_CONFIG_DIR` | Custom directory path for `config.yaml` | `~/.config/sliplane-cli` (or OS equivalent) |
| `SLIPLANE_SECRET_STORE` | Force specific credential store: `dpapi`, `keychain`, `libsecret`, `plaintext` | Auto-detected |
| `SLIPLANE_ALLOW_PLAINTEXT_STORE` | Set to `1` to allow a chmod 0600 file store on headless Linux without DBus/SecretService | `0` |
| `SLIPLANE_API_URL` | Override the API base URL (useful for integration testing against mocks) | `https://ctrl.sliplane.io/v0` |
| `SLIPLANE_PRESETS_URL` | Override the preset catalog URL (same purpose) | `https://sliplane.io/api/presets` |
| `SLIPLANE_PG_CA_FILE` | PEM file with one more CA certificate that `postgres query` trusts, for a database whose certificate is signed by a private CA (a testing aid). Host name checking stays on | Mozilla's roots only |
| `SLIPLANE_SSH`, `SLIPLANE_SSH_KEYGEN` | Use this `ssh` / `ssh-keygen` program instead of the one on `PATH` (the tests use fakes) | looked up on `PATH` |
| `SLIPLANE_SSH_RETRY_MS` | Milliseconds between the checks that sshd has accepted the new key (12 tries) | `5000` |

---

## More SpaceCorps tools

| Tool | What it does |
|:---|:---|
| [Cloudflare CLI](https://github.com/SpaceCorps/Cloudflare-Cli) | DNS, zones, page rules and cache purge on the Cloudflare v4 API. |
| [Storage CLI](https://github.com/SpaceCorps/Storage-Cli) | Upload files and folders to Azure Blob Storage with zip and SAS links. |
| [Bugsink CLI](https://github.com/SpaceCorps/Bugsink-Cli) | Work with the self-hosted Bugsink error tracker. |
| [Notify CLI](https://github.com/SpaceCorps/Notify-Cli) | Send notifications to Slack webhooks, email, system alerts and message boxes. |

See [all SpaceCorps repositories](https://github.com/SpaceCorps). Built by [SpaceCorps](https://spacecorps.tech), the team behind the [Space3d](https://github.com/SpaceCorps/Space3d) game engine and the space MMO [SpaceCorps 2027](https://play.spacecorps.tech/).

---

## Contributing & License

Contributions are welcome! Please submit issues and pull requests to [SpaceCorps/Sliplane-Cli](https://github.com/SpaceCorps/Sliplane-Cli).

Licensed under the [MIT License](LICENSE).
