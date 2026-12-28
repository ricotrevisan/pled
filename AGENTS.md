# Pled — Agent Guide

Pled is an Elixir CLI for developing [Bubble.io](https://bubble.io) plugins locally: pull a plugin into decoded files under `src/`, edit with Git and local tooling, then encode and push back to Bubble.

## Stack & Key Dependencies

- **Elixir / Mix / ExUnit** — language, build tool, and test framework (Elixir, Erlang/OTP, and Zig versions pinned in `.tool-versions`).
- **Req** — HTTP client for the Bubble.io API (`lib/pled/bubble_api.ex`).
- **Burrito** — packages the OTP release into standalone executables (`burrito_out/`).
- **FileSystem** — watches `src/` for `pled watch`.
- **Slugify** — generates readable folder names for decoded elements and actions.

## Architecture

- `lib/pled.ex` (`Pled`) — CLI argument parsing (`parse_args/1`) and dispatch (`handle_command/1`).
- `lib/pled/application.ex` — invokes `Burrito.Util.Args.argv() |> Pled.main()` outside `:test`.
- `lib/pled/commands/` — command modules (`init`, `pull`, `push`, `encode`, `upload`, `watch`, `check_remote`, `status`, `help`, plus `decoder` and `encoder`).
- `lib/pled/bubble_api.ex` (`Pled.BubbleApi`) — Bubble.io API client.
- `lib/pled/sync.ex` — three-way sync engine (baseline, local, remote) shared by `pull`, `push`, `watch`, `check-remote`, and `status`.

## Development & Verification

- Install deps and compile: `mix deps.get && mix compile --warnings-as-errors`
- Format check: `mix format --check-formatted`
- Unit tests (integration tests excluded by default via `mix.exs` alias): `mix test`
- Integration tests (requires Bubble credentials): `mix test --include integration`
- Build standalone executables (requires Zig from `.tool-versions`):
  - Dev target (`macos_arm` in `mix.exs`): `mix release`
  - All release targets (matches `release.sh`): `MIX_ENV=prod mix release --overwrite`
  - Run the built binary from `burrito_out/` (or `./_build/<env>/rel/pled/bin/pled <command>`).

## Configuration

- `.plugin_id` — plugin ID file created by `pled init <url|id>` and committed to plugin repos (`Pled.PluginId` falls back to the `PLUGIN_ID` env var if `.plugin_id` is absent).
- `BUBBLE_COOKIE` — Bubble.io authentication cookie (the only secret; keep out of Git).

## CLI Commands (`lib/pled.ex`)

- `init [url_or_id]` (`--react`, `-v`) — creates `.plugin_id`, `.gitignore`, `AGENTS.md`, and `lib/`.
- `pull` (`--wipe`, `-v`) — fetches plugin JSON from Bubble and decodes into `src/`. Refuses when local edits are unpushed unless `--wipe`; removes entities deleted or renamed in Bubble.
- `push` (`--force`, `-v`) — encodes `src/` and pushes to Bubble. Refuses when the remote moved since the last pull unless `--force`.
- `encode` (`-v`) — encodes `src/` into `dist/plugin.json` without uploading.
- `upload <file_path>` (`-v`) — uploads a file to the Bubble.io CDN.
- `watch` (`--interval <sec>`, `-v`) — keeps `src/` and Bubble in sync via the three-way sync engine (default poll interval: 15s), pausing with a conflict banner when both sides moved.
- `check-remote` (`-v`) — reports three-way sync state (baseline, local, remote) without changing anything.
- `status` (`-v`) — shows environment, auth, and three-way sync status.
- `help [command]` — prints general or command-specific usage.

## Agent skills

### Issue tracker

Issues and specs live in GitHub Issues on `ricotrevisan/pled`, managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical labels, spelled as-is (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout (glossary and ADRs are created lazily when needed). See `docs/agents/domain.md`.
