# Contributing — onboarding & FAQ

New here and want to land a change? This page gets you oriented. The canonical,
always-up-to-date rules live in
[`CONTRIBUTING.md`](https://github.com/vavallee/bindery/blob/main/CONTRIBUTING.md)
in the repo — this wiki page is the friendly on-ramp and a FAQ for the questions
that come up most on Discord.

## Onboarding in five steps

1. **Set up.** Install Go 1.26+ and Node 22+, then:
   ```bash
   git clone https://github.com/vavallee/bindery && cd bindery
   make dev        # backend on :8787
   make web-dev    # frontend dev server (separate terminal, hot reload)
   ```
   Set `BINDERY_DB_PATH=./bindery.db` and `BINDERY_DATA_DIR=.` for a local run (the Linux default is `/config/bindery.db`). The first run prompts you to create an admin account.

2. **Find something to work on.** Browse
   [`good first issue`](https://github.com/vavallee/bindery/labels/good%20first%20issue)
   and [`help wanted`](https://github.com/vavallee/bindery/labels/help%20wanted).
   Comment on the issue so two people don't duplicate work. For anything large,
   open an issue first to confirm scope before writing code.

3. **Understand the shape.** Bindery is one Go binary with the React UI embedded —
   no separate API server, no external database, one SQLite file. The
   [Architecture doc](https://github.com/vavallee/bindery/blob/main/docs/ARCHITECTURE.md)
   maps every package. Backend lives in `internal/` and `cmd/`; the UI in `web/`.

4. **Make the change, then run the checks locally:**
   ```bash
   make check
   ```
   This runs exactly what the gating CI runs (build, the source file size limit,
   vet, golangci-lint, `go test -race`, and the web typecheck/lint/build/test). If it's green, CI
   will be too.

5. **Open the PR.** Fork, branch off `main`, fill in the template, link the issue
   (`Closes #NN`), and add a [changelog fragment](#how-do-i-update-the-changelog)
   instead of editing `CHANGELOG.md`. Sign off every commit (`git commit -s`, see
   [Sign your work](https://github.com/vavallee/bindery/blob/main/CONTRIBUTING.md#sign-your-work-dco)).

## FAQ

### Where do I start if I don't know the codebase?
Pick a small, self-contained package: `internal/opds`, `internal/textutil`,
`internal/decision`, or a single component in `web/src/components/`. Avoid the
biggest/most-active files (`internal/importer/scanner.go`, `internal/api/`,
`web/src/api/`) for a first PR — they're large and frequently mid-refactor, so
you can collide with in-flight work. Ask in the issue first if you want to touch
them.

### One of my CI checks is red — am I blocked?
Probably not. Bindery runs a large security suite (CodeQL, Semgrep, gosec, Grype,
Checkov, Hadolint, gitleaks, ZAP DAST, SBOM, Scorecard) and **most of it is
advisory**. Only three checks are required to merge:

- **lint** (`golangci-lint` + `go vet` + frontend lint/typecheck)
- **validate (Go)** (`go test`; the race shards run separately and are advisory)
- **Security Summary**

A red **Container Scan** is very often a CVE in the base image, unrelated to your
change. If a *non-required* check is red, say so in the PR and a maintainer will
confirm whether it's pre-existing.

### My PR fails lint/tests but passed on my machine — why?
Run `make check` (not just `go test`) — it mirrors CI exactly, including the race
detector, the pinned `golangci-lint` version, and the full web pipeline. Install
the pinned linter with
`go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@v2.11.4`.

### How do database migrations work?
Additive SQL files in `internal/db/migrations/`, named `NNN_description.sql`,
applied at startup. **Use the next free number.** `010` is a deliberate no-op
file. Two files sharing a number are rejected at boot, so if your
branch and `main` both added `0NN`, renumber yours when you rebase. Migrations are
forward-only and must not destructively rewrite existing rows.

### How do I update the changelog?
Don't edit `CHANGELOG.md` — that file is a constant merge-conflict source. Drop a
small fragment in
[`changelog.d/`](https://github.com/vavallee/bindery/tree/main/changelog.d)
instead (one per PR; format in its `README.md`). Preview with `make changelog`. A
maintainer assembles fragments into the changelog at release time.

### Will you accept feature X?
Bindery is intentionally a *download manager* — it acquires, organizes, and serves
books (OPDS/Calibre). It deliberately does **not** track read/unread, reading
progress, ratings, or shelves (that's a library manager's job — use Hardcover or
Audiobookshelf). Integrations that hand books off to other tools are in scope;
re-implementing another tool's job is not. When in doubt, ask on Discord or open
an issue before building.

### How do I report a bug or request a feature?
Use the [issue templates](https://github.com/vavallee/bindery/issues/new/choose).
Real-time help is on [Discord](https://discord.gg/RpuYYRM9cZ), but file a GitHub
issue for anything you want tracked so it isn't lost in chat. **Never** post
security vulnerabilities publicly — open a
[private advisory](https://github.com/vavallee/bindery/security/advisories/new).

### How long until my PR is reviewed / merged?
This is a small-maintainer project with a fast release cadence. Keep PRs focused
and narrow — small, well-tested diffs get reviewed and merged quickest. "Allow
edits from maintainers" stays on by default, so a maintainer may push a small
fixup to your branch rather than round-tripping review comments.

### Can I help with the frontend / translations / docs?
Yes. The UI follows a documented dark-mode + component convention; every
user-facing string goes through i18n (`t()`), and new keys go in
`web/src/i18n/locales`. Docs live in `docs/` (deployment/architecture) and this
wiki (recipes/how-tos). Doc-only PRs skip the heavy CI and are very welcome.

---

See also: [Quickstart](Quickstart) · [Troubleshooting](Troubleshooting) ·
[`CONTRIBUTING.md`](https://github.com/vavallee/bindery/blob/main/CONTRIBUTING.md)
· [`CODE_OF_CONDUCT.md`](https://github.com/vavallee/bindery/blob/main/CODE_OF_CONDUCT.md)
