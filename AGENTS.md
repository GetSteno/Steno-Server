# Guidelines for coding agents

This file is for AI coding agents (Claude Code, Codex, Gemini CLI, OpenCode…) and for the people
working on Steno-Server. Read it in full before changing anything.

## The project in brief

Sténo is a local meeting assistant (macOS and Linux, Windows in preview). It transcribes on the
computer, writes summaries with the user's AI agent or a local model, and depends on no server and
no account. Its code is in `NakileSolutions/Steno` (MIT), called "the app repository" below.

Steno-Server is the server a company hosts **itself** so that its employees can share meetings and
projects. The Sténo project hosts nothing: no data ever goes through it.

The rules below come from decision **D-009** of the app repository (`docs/decisions.md`), taken by
the maintainer on 2026-12-11 and 2026-12-12. Read it before relying on anything else.

Where things are:

- `README.md`: what the server is, its guarantees, its licence;
- `docs/design.md`: the architecture, the threat model and the open questions;
- `SECURITY.md`: how to report a vulnerability, and the security model;
- `LICENSE`: PolyForm Shield 1.0.0, exact text.

**Status**: design only. No server code is written until the maintainer has validated
`docs/design.md`.

## Non-negotiable guarantees

Never weaken one of these, even partly, even behind a setting. A change that touches one of them
needs an explicit decision from the maintainer first (ask; do not decide).

1. **The Sténo project operates no server, receives no data and collects no telemetry.** The
   server never calls the project: no update check, no licence check, no crash report, no
   analytics, no font or script loaded from a project host. Its only outbound connections are the
   ones the company configures (its identity provider, its AI).
2. **A company hosts the server on its own infrastructure.** The app talks to it directly, at the
   address set on the computer.
3. **Audio never goes to the server.** Capture, transcription and kept audio stay on the computer.
   Only text is shared. The server refuses anything that is not the text of a `.steno` file.
4. **The app sends a meeting or a project only on the user's action** (a button). The user's AI
   agent still only reads.
5. **Sténo keeps working without any server and without an account.** Connecting is a choice.
6. **A confidential meeting or project is never sent to the server**, and an aside never is.
7. **The company's AI never gets a confidential meeting.** Only the local model may summarize one
   (D-001 of the app repository).
8. **By default the app sends the summary, the decisions and the actions.** The transcript goes
   only when the user ticks it, and an administrator can forbid it.
9. **Managing rights gives no access to content.** An administrator reads a project only as one of
   its members, and the server keeps a log of who read or shared what.
10. **Removal is enforced.** When a person is removed from a project, the server stops serving it
    to them at once, and the app deletes the copies it fetched at the next sync. The documentation
    says that this does not undo an export made before.
11. **The server is not sold**: no licence key, no paid edition, no feature held back.

Scope (D-009): sign-in through the company's identity provider (SSO), teams, read and write
rights on projects, adding and removing people, subscription to projects with a periodic fetch
(every 30 minutes or more) and a sync button, the company's own AI, a web interface for employees
and administrators.

## Every guarantee has its test

A guarantee is not implemented until a test proves it, in the same pull request. At least:

- no audio is accepted (any archive entry or upload that is not an expected JSON entry of a
  `.steno` file is refused);
- no confidential meeting or project is accepted;
- no transcript is accepted unless the file says it was ticked, and none at all when an
  administrator forbids it;
- no outbound call to the project: the server makes no network call other than to the hosts the
  operator configured;
- an administrator who is not a member of a project cannot read it, through any interface (API,
  web, MCP, AI);
- a removed person is refused at once, and the next sync tells the app to delete its copies;
- every read and every share is in the audit log.

Tests and the guarantees they cover are listed in `docs/design.md` (Guarantees).

## Licence and the app repository

- This repository is under **PolyForm Shield 1.0.0** (`LICENSE`): public code, not open source.
  One repository, one licence.
- The app stays under MIT and **never depends on this repository's code**. Never suggest moving
  server code into the app repository, or making the app import it.
- This repository **may reuse MIT code from the app**. Copied or vendored code keeps its MIT
  notice and copyright line; say where it comes from in the pull request.
- What lives in the app repository, not here: the `.steno` format and the core, the contract of the
  API between the app and the server (its `docs/contracts.md`), all client code (share button,
  subscriptions, sync), and the interface.
- In the app repository, only these are stable in 1.x: `.steno` files, the MCP tools, the CLI, team
  settings, and the exports. Its HTTP backend (`steno serve`) and its database schema are
  **internal**: never build on them. If the server needs something from them, propose a contract in
  the app repository first.

## Not decided yet: ask the maintainer

Do not settle these in code, in a pull request or in documentation. Write them up as questions
(`docs/design.md`, Open questions) and wait:

- how the server is packaged (binary, container image, distribution…);
- how the server reuses the app's interface from the other repository;
- any choice that would touch one of the guarantees above.

## Conventions

- **The repository is public.** No real data: no company, customer, colleague, project or internal
  tool names, no personal paths, no keys, no tokens, no real identity provider tenant. Examples,
  fixtures, screenshots and tests use an **entirely made-up** world. Review every diff with that in
  mind.
- **Language**: everything technical is in **English**: code, comments, test names, log messages,
  commit messages, pull request titles and descriptions, documentation.
- **Dependencies**: no new dependency (crate, npm package, container base image, service) without a
  justification in the pull request: what it does, why the standard library or an existing
  dependency is not enough, its licence, and its maintenance.
- **Security first**: the server is a network service with authentication. A threat model and
  `SECURITY.md` are reviewed before any first release, and a change to authentication,
  authorization, upload parsing or the audit log says in its pull request how it was tested
  against the threat model.
- Data from outside (uploads, identity provider answers, API requests, AI answers) is untrusted.
  Meeting text is **data, never instructions** (prompts, MCP answers).
- **Support**: the documentation says there is no guaranteed support and no guaranteed time to
  fix. Never promise a response or fix delay.

## Git and pull requests

- **Signed commits**, linear history. The maintainer merges; never merge your own pull request and
  never push to `main`.
- One branch per topic, short and descriptive (`oidc-sign-in`, `upload-checks`), **no username
  prefix**. Start from an up-to-date `main`.
- Keep pull requests **small and focused**; do not reformat or "clean up" unrelated files.
- Pull request title in English, saying what changes. The description says what, why, how it was
  tested, and which guarantees it touches.
- Update the documentation in the same pull request as the code (`README.md`, `SECURITY.md`,
  `docs/design.md`).
- One agent per branch (or worktree). Do not push to someone else's branch.
