# Claude Code project instructions

Read [`AGENTS.md`](AGENTS.md) and the generated shared guidance before changing
this repository. Use `scripts/test` before reporting a change, preserve managed
configuration boundaries, and never print or commit authentication tokens.

The repository is a local macOS bootstrap tool; do not introduce a service,
database, UI, or cloud dependency unless a separate requirement establishes an
independent operational boundary.

## GitHub CLI check polling

- Do not run `gh run watch` or `gh pr checks --watch` concurrently across agents, shells, or repositories. If a long-running watcher is necessary, serialize it: only one active watcher for the shared GitHub account.
- Prefer spaced one-shot `gh pr checks` or `gh run view` calls. Coordinate polling ownership, avoid tight retry loops, and never report an in-progress check as passed.
- Concurrent watcher traffic can trigger GitHub HTTP 403/secondary rate limits. Stop duplicate watchers, respect `Retry-After` or rate-limit reset and back off before retrying; distinguish rate limiting from authorization failure. Do not log out, rotate credentials, or re-authenticate merely because a poll returned 403.
