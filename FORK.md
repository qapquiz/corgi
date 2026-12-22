# qapquiz/corgi

A fork of [tals/corgi](https://github.com/tals/corgi) (MIT, Tal Shiri) with crash reporting and the update feed removed. This file is fork-only. Upstream's `README.md` is kept as-is so syncing stays a merge with no doc edits.

## What's different from upstream

| | Upstream | This fork |
| --- | --- | --- |
| Crash reports | On by default, sent to the author's Sentry project, no opt-out | Removed. `src/crash.ts` is deleted and `build.ts` bakes in no Sentry DSN |
| Auto-update | On by default from `corgi.computer`, Ed25519-signed manifests | Off. No feed URL or public key is baked in, so `corgi update` is a no-op |
| Binaries | `curl https://corgi.computer/install.sh \| bash` | GitHub Releases of this repo, built by `.github/workflows/release.yml`: linux x86_64 only |
| Agent hooks and the Pi extension | Installed on first run, local-only | Unchanged |

Everything else is upstream: the daemon, viewer, providers, hooks, remote machines over SSH.

The removal is at the TypeScript level. `native/crash.c` and sentry-native still compile into `libcorgi_system`, but nothing calls `app_crash_init`, so no outbox directory is created and nothing is written or uploaded. `src/telemetry.ts` is upstream's local performance profiler, opt-in via `CORGI_TELEMETRY_DIR`, and never touches the network.

## Install

Releases are under [Releases](../../releases). Each carries one unmanaged binary, `corgi-linux-x86_64`, for Intel/AMD Linux and WSL2 on a PC. (`v0.1.0` and `v0.1.1` also carry `corgi-linux-aarch64` for Linux ARM64 such as a Raspberry Pi; later releases are x86_64 only, and the workflow comment says how to add arm64 back.)

"Unmanaged" means there is no installer and no `corgi update`. You place the binary where corgi expects its releases and write the launcher yourself. Replace `0.1.2` with the version you downloaded.

```sh
mkdir -p ~/.local/share/corgi/releases/0.1.2 ~/.local/bin
cd ~/.local/share/corgi/releases/0.1.2
curl -fsSLO https://github.com/qapquiz/corgi/releases/download/v0.1.2/corgi-linux-x86_64
curl -fsSLO https://github.com/qapquiz/corgi/releases/download/v0.1.2/corgi-linux-x86_64.sha256
sha256sum -c corgi-linux-x86_64.sha256 && mv corgi-linux-x86_64 corgi && chmod 700 corgi
echo 0.1.2 > ~/.local/share/corgi/current
printf '#!/bin/sh\nset -eu\nroot="$HOME/.local/share/corgi"\nv=$(cat "$root/current")\nexec "$root/releases/$v/corgi" "$@"\n' > ~/.local/bin/corgi
chmod 755 ~/.local/bin/corgi
corgi
```

`~/.local/bin` must be on `PATH`; Ubuntu adds it once the directory exists, otherwise add `export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc`.

On first run corgi offers to install its reporting hooks into Claude Code and Codex and its extension into Pi and Oh My Pi. Each is gated on `CORGI_PANE`, `CORGI_SOCKET`, and `CORGI_BIN`, so it does nothing outside corgi, and it talks only to the local daemon over a Unix socket. `corgi integration status` shows what was added, and `corgi integration uninstall [codex|claude|pi|opencode2|omp|antigravity]` removes it.

### WSL2

Run it inside Windows Terminal's WSL profile. Corgi is a terminal UI with no GUI and no systemd dependency; it starts its own daemon on demand. Install the agent CLIs (`claude`, `codex`, `pi`) inside WSL as Linux binaries, since corgi detects Linux executables and ignores `.exe` shims under `/mnt/c`. Closing every WSL window can shut the distro down after a short idle, which kills the daemon; corgi persists sessions under `~/.local/state/corgi` and restores them on the next start.

## Upgrade and downgrade

Download the release, put the binary under `~/.local/share/corgi/releases/<version>/corgi` (mode 0700), and point `current` at the new version. The old directory can stay until you're happy with the new one; `current` is the only thing the launcher reads.

## Uninstall

```sh
corgi integration uninstall          # remove the agent hooks and the Pi extension
corgi shutdown
rm -rf ~/.local/share/corgi ~/.local/bin/corgi
rm -rf ~/.local/state/corgi           # optional: saved sessions and settings
```

## Building

Requirements: Bun. The first build downloads Zig 0.17 and the Ghostty 1.4.0 sources into `.tools` and `native/zig-pkg`, then compiles the native layer, which takes a while.

```sh
bun install --frozen-lockfile
./scripts/zig version
bun build.ts --ci --target linux-arm64 --native-root "$PWD/native/zig-out" --outfile dist/corgi \
  --release-version 0.0.0 --release-commit "$(git rev-parse HEAD)"
./dist/corgi --version
```

Targets are `linux-x64`, `linux-arm64`, and `darwin-arm64`. `build.ts` has no `--sentry-dsn` option in this fork; passing one does nothing. Leave out `--update-url` and `--update-public-key` to keep the binary unmanaged, which is what the release workflow does.

To cut a release, push a `vX.Y.Z` tag. `.github/workflows/release.yml` builds linux x86_64 on a GitHub-hosted runner and attaches the binary and its sha256 file to a GitHub Release. Running the workflow by hand produces a `dev-<sha>` prerelease, but `workflow_dispatch` only works once the workflow file exists on the default branch.

If you want `corgi update` from this fork's releases later: `bun run publish -- --init-key <path-outside-repo>` creates an Ed25519 key and prints the public half; build with `--update-url=<feed> --update-public-key=<hex>`; sign a `manifest.json` per release with the same key and host it under `<feed>/releases/<version>/`. The manifest format and signature check are in `src/updates.ts`.

## Syncing with upstream

```sh
git fetch upstream
git checkout main
git merge upstream/main          # or rebase no-sentry-equivalent commits
bun typecheck.ts
```

The fork's changes are small and sit in files upstream rarely rewrites:

- `build.ts`: one line, `sentryDSN` removed from the build config
- `src/build_config.ts`: the `sentryDSN` export removed
- `src/main.ts`, `src/client.ts`, `src/main.test.ts`: imports and calls of the deleted module
- `src/crash.ts`, `src/crash.test.ts`, `crash-check.ts`: deleted
- `docs/releases.md`: one paragraph

After a merge, confirm nothing reintroduced the module:

```sh
grep -rn 'sentryDSN\|from "./crash"\|crash\.init\|crash\.notePanic' src build.ts
```

Expect no hits. If upstream adds a new `crash.init` call site, delete it the same way. Do not remove `native/crash.c` or the `sentry` entry in `native/build.zig.zon` unless you also rebuild and test the native layer; leaving them keeps the native build identical to upstream's.
