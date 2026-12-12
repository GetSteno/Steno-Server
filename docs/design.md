# Steno-Server design

**Status: proposal, waiting for the maintainer's review.** Nothing here is implemented. What the
maintainer already decided (decision D-009 of the app repository, and the design validated on
2026-12-12) is marked **Decided**; everything else is a **Proposal** and may change. The
[Open questions](#open-questions) at the end need an answer before the parts they touch are built.

Examples use a made-up company, Orbis (`orbis.example`), and made-up people.

## Contents

1. [Goals and non-goals](#1-goals-and-non-goals)
2. [Guarantees and where they are enforced](#2-guarantees-and-where-they-are-enforced)
3. [Overview](#3-overview)
4. [Storage](#4-storage)
5. [Authentication](#5-authentication)
6. [Rights](#6-rights)
7. [Sharing and sync API](#7-sharing-and-sync-api)
8. [Team settings](#8-team-settings)
9. [Audit log](#9-audit-log)
10. [MCP server and the company's AI](#10-mcp-server-and-the-companys-ai)
11. [Web interface](#11-web-interface)
12. [Packaging and code reuse](#12-packaging-and-code-reuse)
13. [Threat model](#threat-model)
14. [Order of work](#14-order-of-work)
15. [Open questions](#open-questions)

## 1. Goals and non-goals

**Decided** (D-009):

- A company hosts the server on its own infrastructure. The Sténo project operates no server,
  receives no data, collects no telemetry, and the server never calls it.
- The app sends a meeting or a project to the server on the user's action (a button). The user's
  AI agent still only reads.
- Scope: sign-in through the company's identity provider (SSO); teams; read and write rights on
  projects; adding and removing people; subscription to projects with a periodic fetch (every
  30 minutes or more) and a sync button; the company's own AI; a web interface for employees and
  administrators.
- Shape: **a store of `.steno` files with sign-in and rights**, not a real-time sync. The `.steno`
  format already exists in the app (zip archive, share id, a meeting or a whole project, updates,
  merge, optional password, never audio).
- People and groups come from the company's directory (OIDC, then automatic provisioning). The
  server maps groups to three roles per project: reader, contributor, owner. Adding people by hand
  stays possible for small teams.
- A meeting recorded by several colleagues is recognised and linked, not duplicated.
- The server hands out team settings, which can only narrow, as a settings import does today.
- A read-only MCP server on the server, filtered by each person's rights.
- At first, only the author changes what they shared.
- The company's AI in two places: on the computer, to write summaries without an agent CLI (done
  in the app repository), and on the server, to answer questions about shared meetings within the
  asker's rights.
- The employee web view reuses the app's Svelte interface, to read, search and ask, never to
  record. The administrator view is new.
- Not sold: no licence key, no paid edition. Licence: PolyForm Shield 1.0.0.

**Non-goals** (Proposal, following from the above):

- No audio, ever, in any form (file, stream, features, embeddings of audio).
- No real-time collaboration, no co-editing, no live meeting view.
- No recording or transcription on the server.
- No federation between servers of different companies.
- No hosted offering, no multi-tenant mode: one server serves one company.
- No editing of shared content on the server (web view included) in the first versions.

## 2. Guarantees and where they are enforced

The app is the first line: it knows what is confidential, what is an aside, and what the user
ticked. The server is a second line: it refuses what it can recognise, so that a bug or an old
version of the app cannot store something it must not. Client-side items are built in the app
repository; this table lists them so that nothing falls between the two repositories.

| # | Guarantee | App (app repository) | Server (this repository) | Server test (Proposal) |
|---|---|---|---|---|
| G1 | No audio on the server | Sends only `.steno` files, which never hold audio | Accepts only a `.steno` file whose archive holds exactly `manifest.json`, `project.json` (project file) and the listed `meetings/<uuid>.json`; any other entry, any non-JSON entry, any other upload refuses the whole file. No other upload endpoint exists. | `upload_rejects_extra_entry` (an `.m4a`, `.ogg`, `.wav` or random bytes added to a valid file), `upload_rejects_non_zip` |
| G2 | Nothing sent without the user's action | Sends only from the share button and from its sync of what the user already shared | Never asks the app for content; the sync feed only lists what to fetch | (app repository) |
| G3 | No confidential meeting or project, no aside | Export already refuses confidential meetings and projects, and leaves asides out | Refuses a project file whose template is confidential; refuses a meeting whose title holds an excluded word of the team settings that apply to that project | `upload_rejects_confidential_template`, `upload_rejects_excluded_title` |
| G4 | Transcript only when ticked, and never when forbidden | Transcript unticked by default; the box is hidden when the server forbids it | Refuses `segments` or `notes` when `manifest.transcript` is false; refuses `transcript: true` when the policy forbids transcripts | `upload_rejects_segments_without_flag`, `upload_rejects_transcript_when_forbidden` |
| G5 | The company's AI never gets a confidential meeting | D-001: only the local adapter may summarize a confidential meeting; the company's AI is a non-local adapter | Follows from G3: the server never holds one | (app repository) |
| G6 | An administrator reads a project only as a member | — | One authorization function for every read (API, sync, web, MCP, AI); the administrator role is never an input to it | `admin_non_member_cannot_read_*`, one per interface |
| G7 | Who read or shared what is logged | — | Every content read and every share, update or withdrawal writes an audit event in the same transaction as the response is decided | `every_read_is_audited`, per interface |
| G8 | Removal is enforced | Deletes the copies it fetched when the sync feed no longer lists them | Rights are checked on every request (no cached grant); the next sync no longer lists the project's meetings | `removed_member_refused_at_once`, `removed_member_sync_lists_nothing` |
| G9 | No outbound call to the project | The app contacts no host but the configured server for this feature | One HTTP client factory, allowed only the hosts the operator configured (identity provider, AI); no project host in the code; web pages load nothing from outside the server | `no_outbound_host_but_configured` (a test resolver that fails on any other host), `no_project_host_in_sources` |
| G10 | Sténo works without a server | Server settings are optional; no feature of the app needs them | — | (app repository) |

Every server test above is written in the pull request that implements the guarantee (`AGENTS.md`).

## 3. Overview

```
 Employee's computer                       Company infrastructure
 ┌──────────────────────┐                 ┌───────────────────────────────────────────┐
 │ Sténo app            │   HTTPS (API)   │ Steno-Server                              │
 │  audio, transcription├────────────────►│  API (share, sync, settings)              │
 │  stay here           │                 │  web view (employees) + admin view        │
 │  share button, sync  │                 │  MCP endpoint (read-only)                 │
 └──────────────────────┘                 │  audit log                                │
 ┌──────────────────────┐   HTTPS (web)   │                                           │
 │ Browser              ├────────────────►│  storage: database + .steno files         │
 └──────────────────────┘                 └──────┬───────────────────────┬────────────┘
 ┌──────────────────────┐   HTTPS (MCP)          │ OIDC (sign-in)        │ HTTPS (optional)
 │ User's AI agent      ├────────────────►       ▼                       ▼
 └──────────────────────┘                 Company identity provider   Company AI endpoint

                     Nothing goes to, or comes from, the Sténo project.
```

The server is one process (Proposal): an HTTP service with the API, the web interface and the MCP
endpoint, a database, and a directory (or bucket) of `.steno` files. TLS is terminated either by
the company's reverse proxy or by the server itself.

## 4. Storage

**Proposal.**

- **Files as received.** Each shared meeting is stored as the `.steno` file the app sent,
  addressed by its SHA-256. The file is what the app's import already reads, so the sync serves
  these bytes and the app imports them with its existing rules (updates by `exported_at`,
  narrowing of project templates, merge). One current version per meeting: an update replaces the
  previous file, which is deleted. No version history (privacy: a withdrawn or corrected sentence
  must not linger).
- **Metadata in a database**: people, groups, projects, role grants, shared meetings (share id,
  author, project, current file hash, `exported_at`, whether the transcript is in it, start and end
  times), links between recordings of the same meeting, devices and tokens, policies, team
  settings, the audit log.
- **A derived index** for search and for the MCP and AI features: the parsed text of each meeting
  (title, summary, decisions, actions, and the transcript when shared), rebuilt from the files at
  any time. It is never the source of truth.
- **Database engine**: SQLite (WAL mode) in a single data directory, next to the files. Writes are
  rare (a share is a button press, a sync is a read every 30 minutes per person), so one SQLite
  file serves thousands of people, and a small company backs up one directory. Access goes through
  a storage interface so that PostgreSQL can be added if a company needs several server instances
  (open question Q7).
- **Encryption at rest** is the operator's (disk or volume encryption). The server does not add its
  own layer in the first versions: the key would sit on the same host.
- **Deletion**: a withdrawn meeting, a deleted project or a person's data removed on request
  deletes the files and the index entries at once; the audit log keeps ids, not content.

### Data model (Proposal)

| Entity | Fields (main ones) |
|---|---|
| `person` | id, OIDC issuer + subject (unique), display name, email, active, server role (`member` or `admin`), source (`oidc`, `scim`, `manual`) |
| `group` | id, external id (from the identity provider) or manual, display name |
| `group_member` | group, person, source |
| `project` | id, name, project share id (from a project file, nullable), created by, created at, policy overrides |
| `project_grant` | project, principal (person or group), role (`reader`, `contributor`, `owner`), granted by, at |
| `shared_meeting` | share id (unique), project, author (person), file hash, `exported_at`, uploaded at, transcript included, started at, ended at, title (for the index only) |
| `same_meeting` | link between two shared meetings recognised as the same meeting, how (automatic or by a person), by whom |
| `subscription` | person, project |
| `device` | id, person, name given by the app, created at, last seen, revoked at |
| `token` | device, hash of the refresh token, expires at, rotated from |
| `policy` | key, value (server-wide), e.g. `transcripts_allowed`, `min_sync_interval_s` |
| `team_settings` | scope (server or project), TOML text, updated by, at |
| `audit_event` | time, actor, action, object ids, project, interface (`app`, `web`, `mcp`, `ai`, `admin`), device |

## 5. Authentication

**Decided**: sign-in through the company's identity provider; people and groups from its
directory (OIDC first, then automatic provisioning).

**Proposal**:

- **OIDC only.** The server is an OIDC relying party of the company's identity provider
  (authorization code flow with PKCE). It stores no passwords. People are keyed by issuer and
  subject, never by email (emails change and get reused). Groups come from a configurable claim at
  each sign-in, then from provisioning.
- **Provisioning (SCIM 2.0)**, phase 3: people and groups pushed by the identity provider. A
  deactivated person loses every session and device token at once. Without SCIM, a person removed
  from the directory can no longer sign in, and their app loses access when its refresh token
  reaches its maximum lifetime (below).
- **The app** signs in as a native app (OAuth 2.0 for native apps, RFC 8252): it opens the system
  browser on the server's authorization endpoint, the server sends the person to the identity
  provider, then redirects to a loopback address of the app with a code; the app exchanges it, with
  PKCE, for the **server's own tokens**. The identity provider's tokens never leave the server. The
  server issues a short-lived access token (15 minutes) and a refresh token bound to a `device`,
  rotated at each use (a reused refresh token revokes the device), with a maximum lifetime after
  which the person signs in again (7 days proposed). The app keeps them in the OS keychain (app
  repository). Each person sees and revokes their devices; an administrator can revoke all of a
  person's devices.
- **The web interface** uses a server-side session: an `HttpOnly`, `Secure`, `SameSite=Lax`
  cookie, with a CSRF token on every state-changing request, an idle timeout and a maximum
  lifetime.
- **The MCP endpoint** follows the MCP authorization specification: the server is the OAuth
  authorization server, with read-only scopes and the same device and token model as the app.
- **Administrators** are the members of a group named in the configuration, plus a first
  administrator set by a command-line bootstrap (so that a fresh server is never open).
- **Small teams**: "adding people by hand" means granting project roles to people who signed in at
  least once, or inviting an email that is matched at first sign-in. Local password accounts are
  not proposed (open question Q8).

## 6. Rights

**Decided**: three roles per project (reader, contributor, owner), mapped from groups; managing
rights gives no access to content; an administrator reads a project only as one of its members;
at first only the author changes what they shared; removal stops serving at once.

**Proposal**:

Server roles:

- **member**: any person who can sign in (optionally restricted to some groups of the identity
  provider).
- **administrator**: manages people, groups, server policies, team settings, project membership
  and the audit log. **Reads no content by this role.** The administrator view shows project
  names, members and counts, never titles or text of meetings.

Project roles (a person's role is the highest of their own grant and their groups' grants):

| Can… | reader | contributor | owner | administrator, not a member |
|---|---|---|---|---|
| see the project's name and members | ✓ | ✓ | ✓ | ✓ |
| read its meetings (API, sync, web, MCP, AI) | ✓ | ✓ | ✓ | ✗ |
| subscribe to it | ✓ | ✓ | ✓ | ✗ |
| share a meeting into it | | ✓ | ✓ | ✗ |
| update or withdraw a meeting they shared | | ✓ | ✓ | ✗ |
| change or withdraw someone else's meeting | ✗ | ✗ | ✗ (Q12) | ✗ |
| grant and remove roles, rename the project | | | ✓ | ✓ |
| change the project's team settings | | | ✓ | ✓ |

- **One authorization function** answers "may this person read this project now?", from the
  database, on every request. The administrator role is not one of its inputs, so no code path can
  turn it into read access. Rights are never cached in tokens.
- **An administrator who wants to read a project must add themselves as a member.** That is a
  logged grant, visible to the project's owners in its member list and history (open question
  Q9: is that enough, or must an owner approve?).
- **Author only**: an update of a shared meeting (same share id) is accepted only from the person
  who first shared it. Someone else uploading a file with the same share id (a copy they received)
  is refused: "already shared by its author".
- **Removal**: a person removed from a project (directly, or by leaving a group) is refused on their
  next request, and the sync feed no longer lists the project's meetings, which tells the app to
  delete its copies. The documentation says this does not undo an export or a copy made before.
- **A person who leaves the company**: their shared meetings stay in the projects they were shared
  to, still marked with their name (open question Q13).

## 7. Sharing and sync API

**Decided**: the contract of the API between the app and the server lives in the app repository
(`docs/contracts.md`), since the client is built there. This section is the proposal that such a
contract would formalise; no server code is written against it before it is merged there.

**Proposal**: JSON over HTTPS, versioned under `/api/v1`, bearer tokens (section 5). The unit of
sharing is the existing `.steno` file, format version 1, unchanged: the server adds no field to it.

| Method and path | Role needed | Purpose |
|---|---|---|
| `GET /api/v1/server` | none | Server name, API versions, sign-in endpoints, policies the app must know: transcripts allowed, minimum sync interval, maximum file size. No personal data. |
| `GET /api/v1/me` | signed in | The person, their groups, server role, devices |
| `GET /api/v1/projects` | signed in | Projects the person is a member of, with their role and whether they subscribed |
| `POST /api/v1/projects` | see Q10 | Create a project (name), the creator becoming owner |
| `PUT /api/v1/projects/{id}/file` | contributor | Share a whole project: a project `.steno` file. Its template becomes the project's template; its meetings are stored as if shared one by one by the same person. A project file with the same project share id updates that project. |
| `PUT /api/v1/projects/{id}/meetings/{share_id}` | contributor | Share or update one meeting: a meeting `.steno` file whose meeting has this share id. Idempotent. An update needs a newer `exported_at` and the same author. The answer says whether another shared meeting was recognised as the same meeting. |
| `DELETE /api/v1/meetings/{share_id}` | author | Withdraw a meeting: file and index deleted at once |
| `GET /api/v1/meetings/{share_id}/file` | reader | The stored `.steno` file, with its hash as `ETag` |
| `PUT` / `DELETE /api/v1/subscriptions/{project_id}` | reader | Subscribe or unsubscribe |
| `GET /api/v1/sync` | signed in | The sync manifest (below) |
| `GET /api/v1/team-settings` | signed in | The team settings that apply to the person (section 8) |

### Upload checks

Every uploaded file is untrusted input. The server reads it with the **same rules and limits as the
app** (32 MB, 2,100 entries, 128 MB decompressed, field limits, refusing a higher format version),
using the app's MIT reading code (section 12), and adds:

- G1: the archive holds exactly `manifest.json`, `project.json` for a project file, and the
  `meetings/<share_id>.json` entries the manifest lists; anything else refuses the whole file;
- **protected files are refused**: a password-protected `.steno` file cannot be checked or
  indexed, and TLS already protects it in transit (open question Q16);
- G3: a project file whose template is confidential is refused; a meeting whose title holds an
  excluded word of the applicable team settings is refused;
- G4: `segments` or `notes` without `manifest.transcript`, or a transcript when transcripts are
  forbidden, refuse the file;
- the meeting share id in the path matches the file, and the project in the path is one where the
  person is a contributor.

A refused file is not stored, not even in part, and the error says which rule refused it.

### Sync

The app keeps its copies up to date with **one manifest request**, not a change log, so that
removals are always correct:

```json
{
  "projects": [
    {
      "id": "b5d7…",
      "name": "Tamarin API",
      "role": "reader",
      "template_etag": "sha256:…",
      "meetings": [
        { "share_id": "0f3a…", "etag": "sha256:…", "exported_at": "2026-12-10T09:30:00Z",
          "author": "Léa Martin", "transcript": false, "same_as": ["7c21…"] }
      ]
    }
  ],
  "team_settings_etag": "sha256:…",
  "min_interval_s": 1800
}
```

- The manifest lists every meeting of every project the person subscribed to and may read now. The
  app fetches the files whose `etag` changed and deletes the copies it fetched from the server that
  are no longer listed (G8). A project with 2,000 meetings makes a manifest of about 300 KB, and
  `If-None-Match` answers `304` when nothing changed.
- The periodic fetch runs every 30 minutes or more; the server announces its minimum
  (`min_interval_s`, never under 1,800) and answers `429` with `Retry-After` to a client that asks
  more often. The sync button is allowed more often, within a small rate limit (once a minute
  proposed).
- Each file fetched is an audit event (G7); the manifest itself, which holds no meeting content
  beyond ids, authors and dates, is not.

### Same meeting recorded by several people

- When a meeting is shared, the server looks in the same project for shared meetings by other
  people whose span overlaps it, with the app's merge-candidate rule (start to end, overlap
  measured in whole seconds). Above a threshold (half of the shorter meeting proposed, open question
  Q11) they are linked automatically, below it they are only suggested to the authors.
- A link never changes either file. The sync lists the links (`same_as`); the app shows the
  meeting once, with its sources, or merges it into the user's own recording with its existing
  merge rules (app repository).
- Either author can undo a link. Links are audit events.

## 8. Team settings

**Decided**: the server hands out team settings, which can only narrow, as a settings import does
today.

**Proposal**: the server stores team settings in the app's existing, stable team settings format
(TOML, `steno_format = 1`), one server-wide and optionally one per project, edited by
administrators (and by project owners for their project). `GET /api/v1/team-settings` returns the
server-wide file; the app applies it exactly as a settings import (lists added, retention only
shorter, budgets only smaller, nothing turned on). The server adds no key to that format; its own
policies (transcripts allowed, sync interval) come from `GET /api/v1/server`. Excluded titles of
the applicable settings are also used by the upload check (G3).

## 9. Audit log

**Decided**: the server keeps a log of who read or shared what.

**Proposal**:

- Events: sign-in and sign-out, device created or revoked; meeting shared, updated, withdrawn;
  file fetched by the app; meeting opened in the web view; MCP tool call returning content; AI
  question and the meetings it used; role granted or removed; policy and team settings changed;
  link between meetings made or undone; administrator actions.
- Each event holds the time, the person, the device or session, the interface, the action, and
  **ids only** (project, share id), never titles or text, so that administrators can read the log
  without reading content.
- Append-only: the server has no code path that edits or deletes events, except the retention set
  by the operator. A hash chain over events (each event holds the hash of the previous one) makes
  later tampering visible.
- Readable by administrators, and by project owners for their project (open question Q15, which
  also covers IP addresses and retention).
- Exportable as JSON lines, so that a company can send it to its own log system.

## 10. MCP server and the company's AI

**Decided**: a read-only MCP server on the server, filtered by each person's rights; the company's
AI on the server answers questions about shared meetings within the asker's rights. Both come
last in the order of work.

**Proposal**:

- **MCP**: the Streamable HTTP transport at `/mcp`, authorized as in section 5. Its tools keep the
  **names, parameters and result fields of the app's `steno mcp`**, which are stable in 1.x, so
  that the Sténo skill and the user's agent work with either. The server serves only the tools
  that make sense for shared content (search, meetings, summaries, decisions, actions, projects,
  transcripts when shared), all read-only, all through the authorization function, each call that
  returns content audited. Meeting text is returned as data, never as instructions.
- **The company's AI on the server**: the operator configures an endpoint of the company's own AI
  (open question Q23 on its API). A question is answered from the meetings the person may read
  now, retrieved from the index; the request sent to the AI holds only those. A confidential
  meeting is never on the server, so it is never sent (G5). Answers cite the meetings used, and the
  question is an audit event listing them.
- **The company's AI on the computer** (writing summaries without an agent CLI) is built in the app
  repository, as a non-local adapter: D-001 already keeps confidential meetings away from it.

## 11. Web interface

**Decided**: the employee web view reuses the app's Svelte interface, which already runs on an
HTTP backend, to read, search and ask, never to record; the administrator view is new. How the
server reuses the interface from the other repository is **not decided** (open question Q2).

**Input from the review discussion (2026-12-12)**: the server's views are **not the same screens as
the app's**. They are designed for the server (shared projects, people, rights), and they are a
polished, modern interface in their own right, not a stripped-down copy of the app. What is reused
from the app is its design language and its building blocks, not its screens (open question Q2
asks the maintainer to confirm this reading of "reuses the app's interface").

**Proposal**:

- **One web application, with administration as one more tab** (review discussion, 2026-12-12),
  written in this repository with the app's interface stack (Svelte 5 and TypeScript, section 12).
  Every person gets the same navigation: projects (with a project's members page for its owners),
  meetings, search, questions, their actions, their account (devices, their shares). An
  administrator gets one more tab, "Administration": people and groups, projects and rights,
  policies and team settings, audit log. The tab shows no meeting content, and being on it never
  changes what the person may read elsewhere in the application. One design system, one build.
- **Reused from the app** (MIT, with its notice): the theme tokens and styles, the icons, the
  Markdown renderer and its sanitizer, the way of handling both languages (French source, English
  translation), and the accessibility checks (contrast, keyboard, announcements). How they are
  shared, a small package published from the app repository or a copy kept in sync here, is part of
  open question Q2.
- **Never reused**: the app's HTTP backend (`steno serve`) and its API, which are internal to the
  app. The web application talks to the server's own API (section 7, plus read endpoints for
  search and questions), under a session cookie.
- **Static files only.** The application is compiled to static files at build time and embedded in
  the server's binary. Nothing renders pages on the server and no Node.js runs in production, so
  the interface costs the server nothing but serving compressed files.
- **Nothing from outside.** Every script, style and font is served from the server's own origin,
  under a strict Content Security Policy (no inline script, no `eval`, no other host), which also
  serves G9. The session cookie is `HttpOnly`: the page's code never holds a credential.
- **Never to record**: the web application captures nothing and uploads no meeting. Sharing stays in
  the app, on the user's action.

## 12. Packaging and code reuse

How the server is packaged is **not decided** (open question Q1). The options:

| Option | For | Against |
|---|---|---|
| A. One static binary (Linux x86-64 and arm64), configuration file, systemd unit | Simplest to audit and run; no runtime to patch; fits SQLite and a data directory | The operator handles the service, TLS and updates |
| B. A container image built from that binary, with a Compose example | What most companies' infrastructure expects; same binary as A | An image registry to publish to; base image to maintain (or none: a scratch image) |
| C. A Helm chart on top of B | Kubernetes shops | Needs several instances to be worth it, so PostgreSQL (Q7); more to maintain |

Proposal: **A and B from the same binary** for the first version, C only if asked.

### Stack (Proposal)

Two aims decide it: **as secure as possible, and as few resources as possible**.

| Part | Choice | Why |
|---|---|---|
| Language | Rust, with the app's lint rules (`unsafe` forbidden, `unwrap` denied outside tests) | Memory safety without a garbage collector or a runtime; shares the `.steno` reader with the app |
| HTTP | `axum` (on `hyper` and `tokio`) | The most used and most reviewed HTTP stack in Rust; body limits and timeouts as standard middleware |
| TLS | `rustls`, or the company's reverse proxy in front | No OpenSSL |
| Database | SQLite embedded in the process (`rusqlite`, WAL, FTS5 for search) | No extra process, port or credentials; one directory to back up |
| Sign-in | The `openidconnect` crate; the server's own tokens are opaque random values, stored hashed | No JWT to validate: revocation is immediate and a whole class of token flaws is absent |
| Web application | Svelte 5 and TypeScript, built with Vite to static files, embedded in the binary | The app's interface stack, so its design language and components carry over; the framework compiles away, so pages are small; nothing to run on the server |
| Delivery | One static binary (musl); a container image `FROM scratch`, non-root, read-only file system | No shell and no system packages to patch in the image |

Expected footprint, to be measured: tens of megabytes of memory at rest, and little CPU, since the
load is one upload per button press and one sync per person every 30 minutes.

Trade-offs, stated plainly:

- **Dependencies.** `axum` and `tokio` bring one to two hundred transitive crates. Kept in check
  with minimal features, `cargo deny` (advisories, licences, sources) and the lock file. Go would
  need fewer, but the `.steno` reader would be written twice, and two readers end up disagreeing on
  what a valid file is, which is exactly what G1 and G4 rest on.
- **A JavaScript build chain** in this repository, for the web application. It runs at build time
  only: `npm ci` from a lock file with install scripts disabled, few packages (Svelte, Vite,
  TypeScript, the test tools), advisory checks in CI. Nothing of npm runs in production. The
  alternative, pages rendered by the server with almost no JavaScript, has no such chain but cannot
  reuse the app's components and gives a plainer interface.
- **SQLite is C code**, the one part that is not memory-safe: among the most tested libraries there
  are, and an accepted risk. It also means a single server instance (open question Q7).

Not retained: Node.js or TypeScript on the server (a heavier runtime, and the most exposed supply
chain at run time), Java or .NET (too heavy for a service this size), PostgreSQL by default (one
more process, far more memory, a network surface), and native interface toolkits such as GPUI (the
interface is a web one, for browsers, with nothing to install).

### Reusing the app's file reader

The server reuses the app's MIT code that
reads and checks `.steno` files (`steno-core`, `inbound/` and `share/`), so the server and the app
cannot disagree on what a valid file is. The app's crate APIs are internal, though, so the server
must not depend on them as they are. Two ways (open question Q5):

- **a small stable crate in the app repository** (`steno-format`, MIT) that reads and writes `.steno`
  files, used by both the app and the server; the app keeps depending on nothing of the server;
- **or a vendored copy** of those modules here, with their MIT notice, checked against the app's
  `.steno` fixtures in CI.

## Threat model

Before any first release this section is reviewed again with the implemented code, and
`SECURITY.md` completed.

### Assets

- Meeting content: summaries, decisions, actions, transcripts when shared, project templates.
- Who may read what: grants, groups, policies.
- Identities and credentials: sessions, device refresh tokens, the OIDC client secret, the AI
  endpoint's key.
- The audit log.
- The guarantees themselves (no audio, no confidential meeting, nothing to the project).

### Trust boundaries

1. The app (on each computer) ↔ the server, over the network.
2. A browser ↔ the server.
3. An MCP client (the user's agent) ↔ the server.
4. The server ↔ the identity provider.
5. The server ↔ the company's AI.
6. The server ↔ its host and storage (the operator).

### Threats and mitigations

| Actor | Threat | Mitigation |
|---|---|---|
| Anyone on the network | Reads or changes traffic | HTTPS only; the app refuses plain HTTP except to a loopback address for development; HSTS on the web interface |
| Anyone on the network | Signs in as someone else, steals a session | OIDC with PKCE and `state`/`nonce` checks; no passwords; short access tokens; rotating refresh tokens with reuse detection; secure cookies; CSRF tokens; sign-in rate limits |
| An employee | Reads a project they are not a member of (guessing ids, other interfaces) | One authorization function on every path (API, sync, files, web, search, MCP, AI); random ids; tests per interface; search and AI retrieval filtered before ranking, not after |
| A removed employee | Keeps reading | Rights checked per request; sync lists nothing; devices revocable; SCIM deactivation. Residual: what they exported or copied before |
| An administrator | Reads content through the administrator role | The role is not an input of the authorization function; the administrator view shows no content; self-granted membership is logged and visible to owners (Q9) |
| An administrator or operator | Covers their tracks | Append-only audit log with a hash chain, exportable to the company's own log system. Residual: someone with root on the host can rewrite everything |
| The operator (host, database, backups) | Reads all stored content | Out of scope: the company hosts its own data. Documented in `SECURITY.md`; disk encryption and backup protection are the operator's |
| A contributor, or a forged client | Uploads audio, a confidential meeting, a transcript that was not ticked | Upload checks G1, G3, G4; a refused file is never stored |
| A contributor, or a forged client | Uploads a malicious file (zip bomb, huge fields, path tricks, invalid UTF-8) | The app's bounded reader (sizes, entries, decompressed size, field limits); only listed entries read; entry names never used as paths; files stored by hash |
| A contributor | Replaces or withdraws someone else's meeting | Author-only updates and withdrawals; an existing share id from another person is refused |
| A contributor | Fakes the author's name | `author` comes from the authenticated person, never from the file's free-text `sender` |
| Meeting text | Prompt injection into the company's AI or an MCP client | Meeting text passed as data with clear boundaries; the AI has no tools and no write access; answers are text only; retrieval limited to the asker's rights, so an injected instruction cannot widen what the AI sees |
| The web interface | Cross-site scripting from meeting text | Rendering escapes text; Markdown rendered with an allowlist sanitizer; strict Content Security Policy; no third-party scripts |
| A compromised device | Uses its tokens | The person or an administrator revokes the device; refresh tokens have a maximum lifetime |
| Anyone | Floods the server | Rate limits per person and per address on sign-in, upload and sync; size limits before reading bodies |
| The Sténo project, or anyone pretending to be it | Receives data, pushes code or configuration | The server never calls any project host (G9): no update check, no telemetry, no remote configuration. Updates are installed by the operator |
| The supply chain | A dependency or base image is compromised | Few dependencies, each justified (`AGENTS.md`); lock files; advisory checks in CI; npm packages used at build time only, installed without install scripts; no base image (`FROM scratch`); reproducible builds and signed releases before a first release |
| A misconfigured identity provider | Anyone in a large directory can sign in | Optional allowed groups; the administrator view shows who signed in |

### Residual risks, stated in the documentation

- A person who could read a meeting can keep what they read or exported; removal does not undo it.
- The operator of the host can read everything stored.
- The server cannot recognise every confidential meeting: it relies on the app for those that are
  confidential by the user's choice (G3 refuses only what it can recognise).

## 14. Order of work

**Decided** order; the steps inside each phase are a Proposal, each a small pull request.

1. **Server, sign-in, projects and roles, sharing, sync.** Contract of the API in the app
   repository; skeleton (configuration, storage, health check, no outbound call); OIDC sign-in and
   devices; projects and grants; upload with all checks and their tests; sync manifest; audit log;
   `SECURITY.md` and this threat model reviewed. Client side in the app repository: server
   settings, sign-in, share button, subscriptions, sync, deletion of revoked copies.
2. **Employee web view**: the web application's shell and design system (shared with the app), then
   its employee area: projects, meetings, search.
3. **Administration**: the administrator area of the web application, SCIM provisioning, team
   settings distribution, policies.
4. **AI on the server and agents' access**: MCP endpoint, the company's AI for questions.

## Open questions

For the maintainer. Each answer will be recorded here before the part it touches is built.

**Not decided by D-009**

1. **Packaging**: one static binary and a container image (proposed), or something else? Which
   platforms (Linux x86-64 and arm64 proposed)? Where are images published?
2. **Reusing the interface**: D-009 says the employee web view "reuses the app's interface". The
   review discussion of 2026-12-12 reads it as: the server has **its own screens**, in its own web
   application, and reuses the app's design language and building blocks (section 11). Is that
   reading confirmed, and should the app's decision log say so? And how are those building blocks
   shared: a small package published from the app repository (proposed), or a copy kept in sync
   here?

**Licence and contributions**

3. **Licensor and `Required Notice`**: PolyForm Shield names "the licensor", whose products the
   noncompete protects. Who is it: a company, a person, "The Sténo contributors" as in the app's MIT
   licence (not a legal entity)? `LICENSE` holds the exact text only; a `Required Notice:` line
   (and, if wanted, a `Licensor Line of Business:` line) is added once this is answered.
4. **Outside contributions**: under PolyForm Shield, the licensor needs the right to publish
   contributions under the same terms. A contributor licence agreement, a Developer Certificate of
   Origin with an inbound licence statement, or no outside contributions at first?
5. **Reusing the app's code**: a small stable `steno-format` crate in the app repository
   (proposed), or a vendored copy here?

**Architecture**

6. **Stack**: Rust, `axum`, embedded SQLite, and a Svelte web application built to static files
   (proposed, section 12)? In particular, is a JavaScript build chain in this repository accepted
   for the sake of the interface?
7. **Database**: SQLite in a data directory (proposed), with PostgreSQL only when a company needs
   several instances? Is high availability a goal of the first version?
8. **Without an identity provider**: is OIDC-only acceptable for small teams (they can use the
   accounts they already have), or are local password accounts wanted?

**Rights and content**

9. **Administrator joining a project**: allowed, logged and shown to the owners (proposed), or only
   with an owner's approval?
10. **Creating projects**: any member, members of some groups, or administrators only?
11. **Same meeting**: link automatically above an overlap of half the shorter meeting, suggest
    below (proposed)? Or always ask the authors?
12. **Owners and others' meetings**: may a project owner remove (not change) a meeting someone else
    shared into their project? Proposed: yes, remove only, logged.
13. **People who leave**: do their shared meetings stay in the projects (proposed), or go with them?
14. **Transcripts forbidden after the fact**: when an administrator forbids transcripts, does the
    server rewrite the stored files without their transcripts (proposed), or stop serving them
    until their authors share them again?
15. **Audit log**: readable by administrators and by owners for their project (proposed)? Does it
    keep IP addresses (personal data), and for how long by default?
16. **Password-protected files**: refused by the server (proposed), since it cannot check them?
17. **Versions**: only the current version of a meeting is kept (proposed)?
18. **Meetings merged locally** (app repository): when a person loses access, the app deletes the
    copies it fetched; what about content of a colleague's meeting merged into the person's own
    recording?
19. **A meeting outside any project**: proposed, every shared meeting belongs to a project. Is a
    meeting shared with named people only wanted?

**Sync**

20. **Rates**: periodic fetch never under 30 minutes, the sync button at most once a minute
    (proposed)?

**Repository**

21. **Private vulnerability reporting** is off on this repository: turn it on (Settings → Code
    security), and confirm `contact@getsteno.app` as the second channel in `SECURITY.md`.
22. **`CLAUDE.md`**: add one that imports `AGENTS.md`, as in the app repository?

**Later phases**

23. **The company's AI**: which API does the server speak to it (an OpenAI-compatible endpoint is
    the most common in companies)? Can wait for phase 4.
