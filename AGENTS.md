# Limelit Open agent guide

As of 2026-12-29, verified against the code

## Purpose and scope

A single Go binary tracks brand and competitor mentions and citations in AI answers. It stores one tracked property per SQLite database and serves an embedded dashboard and a Model Context Protocol (MCP) server. Limelit Cloud is an external service. This repo contains its relay, import, upgrade, and sync clients.

## Where to work

| Topic | Path |
|---|---|
| CLI and scheduler | `cmd/limelit/main.go` |
| HTTP routing and dashboard setup | `internal/httpx/server.go`, `internal/ui/app.go`, `internal/ui/wizard.go` |
| MCP tools and HTTP transport | `internal/mcpserver/` |
| Configuration and provider credentials | `internal/config/`, `internal/credentials/` |
| Target syntax and supported provider combinations | `internal/target/`, `internal/provider/registry_default.go` |
| Evaluation, mention matching, and citation classification | `internal/runner/`, `internal/mentions/`, `internal/citations/` |
| SQLite access and migrations | `internal/store/`, `internal/store/migrations/` |
| Dashboard and MCP metrics | `internal/metrics/` |
| CI and release packaging | `.github/workflows/ci.yml`, `.github/workflows/release.yml`, `.goreleaser.yaml` |
| Container build and startup | `Dockerfile`, `deploy/cloudbuild.yaml`, `deploy/entrypoint.sh` |

## Main flows

1. **Start and configure.** `limelit serve` opens or creates the database, applies embedded migrations, and serves the dashboard. Open `/setup` on a fresh instance to save the brand, competitors, prompts, and provider targets in SQLite. `limelit.yaml` can set the schedule and daily ceiling. Saved Settings take precedence. `serve` checks the YAML tracking fields at startup, but they do not populate SQLite.
2. **Measure and read.** `limelit run`, the dashboard, the scheduler, and MCP all enter the same runner. It pairs active prompts with enabled targets, checks the daily ceiling, and claims the run in SQLite before calling providers. It stores answers and their derived mentions, citations, and search queries. The dashboard and MCP compute metrics from the same stored evidence. Failed calls and missing answer surfaces are excluded from visibility denominators.
3. **Connect through MCP.** `limelit mcp` uses stdio. `limelit serve` exposes `/mcp` over HTTP with bearer authentication. For `reevaluate_prompt` or `reevaluate_all_prompts`, preview with `dry_run=true`, show the plan, and wait for confirmation before passing `dry_run=false`. Pass the returned `evaluation_id` to `get_run_activity` until it reports `done`, `failed`, or `cancelled`.

## Delivery

- Pull requests and pushes to `main`, including merges, run CI. A push of a `v*` tag runs the release workflow. It tests first, publishes macOS and Linux archives and checksums to GitHub Releases, then publishes a Linux container image to GitHub Container Registry with the version and `latest` tags. Every `v*` tag, including a release candidate, becomes the latest release that the README quick start downloads, so never push one as a test.
- The separate Cloud Build configuration builds and pushes an image when submitted manually. A rollout of the public demo is not defined in these workflows or in Cloud Build. A merge to `main` does not update a running instance through the repo's CI.

## Pitfalls

- Use the same `LIMELIT_DATA_DIR` for `serve`, `mcp`, and `run`. The default `./data` is relative to each process; launching from another directory can create a separate empty database.
- Reserve stdout for MCP frames in `limelit mcp`. Send logs to stderr. The bearer check on `/mcp` does not protect the dashboard routes. Use `limelit serve --addr 127.0.0.1:1515` for local work and keep write-enabled dashboard routes off public interfaces.
- `LIMELIT_DEMO` blocks dashboard writes and removes MCP evaluation and publishing tools, but a configured scheduler still runs. Real provider calls can cost money. Keep the `live` build tag off for routine tests. `limelit prnow submit --yes` and `prnow_submit_release` with `dry_run=false` send a real press release that cannot be taken back once editorial work starts.
- Pause a target to preserve its history. Deleting a target or a prompt cascades to its answers. `make clean` removes the default `data` directory. SQLite uses a write-ahead log, so copying only the main database file while writers are active can miss committed data. For stored data, `.gitignore` covers only `data/`: never commit a database or `secret.key` from another data directory, or the `limelit-export` directory that a CSV export creates.
- Keep the existing copyright header on new Go source files. The license test checks it.

## Checks

CI uses Go 1.25 and runs these commands from the repository root.

```sh
test -z "$(gofmt -l . | tee /dev/stderr)"
go vet ./...
go build ./...
go test ./... -count=1
```
