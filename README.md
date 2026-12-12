# Steno-Server

Self-hosted team server for [Sténo](https://github.com/NakileSolutions/Steno): share meetings and
projects inside your company, with your own sign-in and access rights. Audio never leaves each
computer, and nothing goes through us.

> **Status: design only.** There is no server code yet. This repository holds the proposed
> architecture ([`docs/design.md`](docs/design.md)), waiting for the maintainer's review. Nothing
> here can be installed or run today.

## What it is

Sténo is a local meeting assistant (macOS and Linux, Windows in preview): it transcribes on the
computer, writes summaries with the user's AI agent or a local model, and needs no server and no
account. Its code is in [`NakileSolutions/Steno`](https://github.com/NakileSolutions/Steno), under
the MIT licence.

Steno-Server is the server **a company hosts itself**, on its own infrastructure, so that its
employees can share meetings and projects with each other. The Sténo project hosts nothing,
receives nothing and collects no telemetry: the app talks directly to the company's server, at
the address set on each computer.

Intended scope (decision D-009 of the app repository, `docs/decisions.md`):

- sign-in through the company's identity provider (SSO);
- teams, read and write rights on projects, adding and removing people;
- subscribing to projects, with a periodic fetch (every 30 minutes or more) and a sync button;
- the company's own AI, limited to what each person may read;
- a web interface for employees (read, search, ask) and for administrators.

It is a store of `.steno` files with sign-in and rights, not a real-time sync service.

## What it guarantees

These come from the maintainer's decision and are not up for trade-offs in this repository:

- **Audio never goes to the server.** Capture, transcription and kept audio stay on the computer.
  Only text is shared.
- **Nothing is sent without the user's action.** The app sends a meeting or a project when the
  user presses a button. The user's AI agent still only reads.
- **Confidential meetings and projects are never sent**, and neither is an aside.
- **The transcript is sent only when the user ticks it**; by default the app sends the summary,
  the decisions and the actions. An administrator can forbid transcripts altogether.
- **The company's AI never gets a confidential meeting**: only the local model on the computer
  may summarize one.
- **Managing rights gives no access to content.** An administrator reads a project only as one of
  its members, and the server logs who read or shared what.
- **Removal is enforced.** When a person is removed from a project, the server stops serving it to
  them, and the app deletes the copies it fetched at the next sync. This does not undo an export
  or a copy made before the removal.
- **The server never calls the Sténo project**: no telemetry, no update check, no licence check.
- **Sténo keeps working without any server and without an account.** Connecting to one is a
  choice.

Each guarantee gets an automated test when it is implemented ([`AGENTS.md`](AGENTS.md)).

## Planned architecture

> **A proposal, not a decision.** The drawing follows [`docs/design.md`](docs/design.md), with the
> stack proposed in [pull request #2](https://github.com/GetSteno/Steno-Server/pull/2), and the
> issues of this repository. It says, part by part, what the maintainer decided, what is proposed
> and what is still open. Nothing in it settles an open question.

[![Planned architecture of Steno-Server, in five levels: people and their tools, transport, the server as one process, the company's infrastructure, delivery and guarantees](docs/architecture.svg)](docs/architecture.svg)

The same content in two other forms:

- [`docs/architecture.csv`](docs/architecture.csv): a table with one row per fact, its status, and
  the guarantees and issues it refers to. Easier to read on a small screen;
- [`docs/architecture.excalidraw`](docs/architecture.excalidraw): the drawing itself, to edit in
  Excalidraw.

In short:

| Level | Part | Technologies and specifics | Status |
| --- | --- | --- | --- |
| People and their tools | Sténo app | Tauri 2 desktop app, Rust core, local SQLite. Sends `.steno` files (text only), and only on the user's action | Decided (D-009) |
| | Web browser | Svelte 5 and TypeScript, compiled to static files that the server serves | Proposed |
| | A person's AI agent | MCP over Streamable HTTP, read-only | Proposed |
| Transport | HTTPS only | TLS by `rustls` or by the company's reverse proxy | Proposed |
| The server: one process | The whole process | Rust, one static binary, one Cargo workspace | Proposed. Its split into crates is proposed in review, in no issue yet |
| | Interfaces | `axum` on `hyper` and `tokio`: the app API under `/api/v1`, sign-in and sessions (OIDC with PKCE, opaque tokens stored hashed), the web application, the MCP endpoint | Proposed |
| | Use cases and rules | Plain Rust: authorization, upload checks, sharing and sync, audit | Proposed |
| | Storage | SQLite embedded in the process (`rusqlite`, WAL), an FTS5 search index, files addressed by their SHA-256 | Proposed |
| | Outbound calls | One HTTP client factory, allowed only the hosts the operator configured | Proposed |
| The company's infrastructure | Data directory | One directory: the SQLite database and the `.steno` files | Proposed |
| | Identity provider | OIDC for sign-in, SCIM 2.0 for people and groups | Sign-in through the company's provider is decided (D-009). OIDC and SCIM are proposed |
| | Company AI endpoint | Set by the operator, and given only what the asker may read | Decided (D-009). Which API is open |
| | The Sténo project | No connection, ever, in either direction | Never |
| Delivery | Binary and image | One static binary, and a container image built from it | Not decided |

## Licence

Steno-Server is published under the [PolyForm Shield License 1.0.0](LICENSE). The code is public,
but this is **not an open source licence**. In short, and the [licence text](LICENSE) is what
counts:

- you may use, host, study and change the server, including inside your company, free of charge;
- you may not use it to provide a product that competes with it or with Sténo.

The server is not sold: there is no licence key and no paid edition. The licence only prevents
someone else from selling it.

The Sténo app stays under MIT and never depends on this repository's code. This repository may
reuse MIT code from the app, keeping its notice.

## Support

There is **no guaranteed support and no guaranteed time to fix** anything, security issues
included. The project is maintained on a best-effort basis. Companies that host the server are
responsible for operating it: TLS, backups, updates, identity provider configuration.

## Security

Please report vulnerabilities privately: see [`SECURITY.md`](SECURITY.md).

## Contributing

Read [`AGENTS.md`](AGENTS.md) first: it holds the rules for people and coding agents working on
this repository. Pull requests are reviewed and merged by the maintainer.
