# Development Conventions

Working conventions established while building the bootstrap CLI (issue #1). Not architecture — see `Architecture.md`/`Roadmap.md` for that — this page is about *how* we work: branching, PRs, Go project layout, and tooling.

## Docs live in the wiki, not in-repo

Design docs (`Architecture.md`, `Roadmap.md`, `Open Questions.md`, `Rough Notes.md`) live in this wiki, not under `docs/` in the main repo — that was tried initially and deliberately removed. The devcontainer clones this wiki to a sibling `../wiki` directory automatically (`.devcontainer/scripts/0-clone-wiki.sh`), so it's available locally without extra setup. Code-level docs (READMEs, package comments) stay in the main repo as usual.

## Branching & issues

- One branch per issue, named `eharvey/#<issue-number>` (e.g. `eharvey/#1`, `eharvey/#6`).
- Work lands via PR, not direct pushes to `main`.
- PR body includes `Closes #<issue-number>` so merging auto-closes the issue — don't close issues manually.

## PR body format

PRs use two sections:

```markdown
## Plan

<What this PR does and why, with enough rationale that a reviewer doesn't
have to re-derive design decisions — e.g. why an algorithm/library/default
was chosen, what alternatives were ruled out and why.>

## Test plan

- [x] <concrete check, e.g. specific test command or manual verification step>
- [x] ...
```

Keep the "why" in the PR description, not in code comments — code comments should only explain non-obvious *invariants*, not the history of how a feature came to be.

## Roadmap checklist convention

When a `Roadmap.md` checklist item is completed, check it off in the same commit/PR style as the work itself (separate wiki commit, not bundled into the code PR) and annotate which issue closed it:

```markdown
- [x] Offline self-signed cert/key generation: DONE; see #1
```

This keeps `Roadmap.md` as a live, skimmable status board rather than a static spec.

## Go project layout

Established by the bootstrap CLI (`internal/cert`, `cmd/bootstrap`):

- One binary per `cmd/<binary>/` directory, with `main.go` just wiring up `os.Exit` around a `cmd.Execute()` call.
- Cobra-based CLIs keep their command tree under `cmd/<binary>/cmd/`: a `root.go` defining the root command, and one file per subcommand (e.g. `gen_cert.go`) that self-registers via `init()` calling `rootCmd.AddCommand(...)` — so `root.go` never needs to know about every subcommand that exists.
- Core logic (anything with real behavior worth unit testing, e.g. crypto, parsing, rendering) lives in `internal/<package>/`, decoupled from cobra/CLI concerns entirely — it takes plain Go types in, returns plain Go types out. This is what makes it reusable later (e.g. the web app importing the same cert-generation logic the bootstrap CLI uses) without dragging in CLI flag-parsing.
- Module path: `github.com/ehharvey/homelab-ops` — everything (bootstrap CLI, and eventually the web app) lives in one module/repo per the Roadmap, so `internal/` packages are shared freely across binaries in this repo.

**Prefer stdlib over vendoring a big dependency for a small piece of logic.** When the bootstrap CLI needed self-signed cert generation, Incus itself exports the exact same logic (`github.com/lxc/incus/v7/shared/tls.GenerateMemCert`) — but importing it would pull in that module's full daemon dependency tree (~1000 lines of unrelated `go.sum`, including things like AWS SDK and dqlite) for one ~40-line helper. We replicated Incus's cert shape (ECDSA P-384, 10-year validity, `ExtKeyUsageClientAuth`) using only `crypto/x509` instead. Default to this judgment call: copy a small, stable algorithm rather than import a large module for it, especially when the upstream package isn't designed as a stable public API (Incus's own module has already bumped v6→v7).

## Linting & CI

- `golangci-lint` config lives in `.golangci.yml` at the repo root. Start from `default: standard` and add linters deliberately rather than maximal strictness — e.g. `gosec` is non-negotiable for any package handling key material, but noisy style linters (`cyclop`, `dupl`, `funlen`, `wsl`, etc.) are left off a young codebase to avoid PR friction.
- `Makefile` targets: `build`, `test` (`-race -cover`), `lint`, `fmt`, `tidy`, `clean`. Plain Make — no justfile/task-runner, since Make is already in the devcontainer base image.
- CI (`.github/workflows/ci.yml`) runs two parallel jobs on push/PR to `main`: `build-test` (`go build` + `go test`) and `lint` (`golangci-lint-action`). Pin `golangci-lint-action` below `@v9` — `v9` requires the node24 runtime; `v8` is the safe pin against `golangci-lint >= v2.1.0`.
- `golangci-lint` isn't preinstalled in the devcontainer; install it locally with `go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@<version>` (matching the version pinned in CI) before running `make lint`.

## Generated artifacts never get committed

Anything an offline tool generates locally (certs, keys, seeds, images) goes under a single gitignored directory (e.g. `bootstrap-output/`) rather than scattered paths — one `.gitignore` entry covers all of it, and it's much harder to accidentally commit a private key.
