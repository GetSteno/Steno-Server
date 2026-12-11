# Security

Steno-Server holds the meetings a company's employees share with each other: summaries,
decisions, actions and, when allowed, transcripts. It is a network service with authentication,
so its security comes before its features. Please report any vulnerability responsibly.

## Reporting a vulnerability

- **Do not disclose** the vulnerability in a public issue, discussion or pull request.
- Use GitHub's private reporting (the repository's **Security → Report a vulnerability** tab), or
  write to **contact@getsteno.app** with the subject "Sténo server security".
- Describe the vulnerability, the version or commit, the steps to reproduce it, and its impact.
  Use made-up data only: never send real meeting content, real names or real tokens.

There is **no guaranteed support and no guaranteed time to acknowledge or fix** a report. The
project is maintained on a best-effort basis. You will be credited in the release notes if you
wish.

## Supported versions

None: there is no release yet, and no server code. This section will say which versions receive
security fixes once a first version is published.

## Security model

The full threat model is in [`docs/design.md`](docs/design.md#threat-model). It must be reviewed,
and this section completed, before any first release. In short:

### What never reaches the server

- **Audio.** Capture, transcription and kept audio stay on each computer. The server accepts only
  the text entries of a `.steno` file and refuses anything else.
- **Confidential meetings and projects, and asides.** The app never sends them; the server also
  refuses what it can recognise as confidential (a confidential project template, a title with an
  excluded word of the team settings).
- **Transcripts that were not ticked.** The app sends the summary, the decisions and the actions by
  default; the transcript only when the user ticks it, and never when an administrator forbids it
  (the server then refuses it too).

### Who can read what

- People sign in through the company's identity provider. The server keeps no passwords.
- A person reads a project only as one of its members (reader, contributor or owner). Being an
  administrator of the server gives **no access to content**.
- Every read and every share is written to an audit log (who, what, when, through which
  interface).
- When a person is removed from a project, the server stops serving it to them at once, and the app
  deletes the copies it fetched at the next sync. **This does not undo an export or a copy made
  before the removal**: once someone has read a meeting, the server cannot take it back.

### What leaves the server, and to whom

- **Never to the Sténo project.** The server makes no call to the project: no telemetry, no update
  check, no licence check.
- To the company's **identity provider**, to sign people in.
- To the company's **own AI**, when the operator configures one, with only what the asking person
  may read. A confidential meeting never reaches the server, so it never reaches that AI.

### What the operator is responsible for

The company that hosts the server is responsible for the host, its disk encryption and backups,
TLS in front of the server, the identity provider's configuration, and applying updates. Anyone
with administrative access to the host or its database can read the stored meetings: the
"administrators have no access to content" guarantee is about the server's administrator role, not
about the people who run the machine.
