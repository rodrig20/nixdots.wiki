# Development

_Generated from `templates/`, `lib/`, `proxy/` and `.github/workflows/`. Do not edit manually._

## Wiki automation

`.github/workflows/update-wiki.yml` runs on pushes to `main` that touch the source directories and on manual dispatch. It runs `scripts/generate-wiki.sh`, checks out `<repo>.wiki`, copies the generated pages and pushes them as `github-actions[bot]`. Wiki pages are a build artifact, not a second place to maintain documentation. Manual edits in the wiki are overwritten.

## Templates

- `templates/base/.envrc`: once in the project dir, run: direnv allow
- `templates/base/flake.nix`: Minimal base flake. Add your own inputs, packages, and devShells here.

## Library helpers

- `lib/cache/builder.sh`: Build, filter and upload a Nix binary cache to GHCR (OCI). Entry point only: shared defaults and info/err, then sources lib/cache/*.sh (one file per responsibility, the map lives in the README). Derived from cmspam/nixcache-oci @ 838bed6046ff2f0428b49485ebd07269cd0fc399 and split into files locally, so re-syncing means re-applying that split by hand. Design: each locally-built NAR becomes an OCI blob, each store path a tagged manifest, and a "cache-index" tag maps store hashes to those manifests. Upstream-available paths are never uploaded.
- `lib/cache/export.sh`: Export store paths as compressed NARs + narinfo (text written by narinfo.py).
- `lib/cache/index.sh`: Upload NARs to GHCR and merge the cache-index tag (JSON from merge-index.py).
- `lib/cache/merge-index.py`
- `lib/cache/narinfo.py`
- `lib/cache/oci.sh`: GHCR/OCI registry API: token exchange, blob upload, manifest read/write.
- `lib/cache/paths.sh`: Discover and build flake outputs, then keep only locally-built (unsigned) paths.
- `lib/cache/pipeline.sh`: Orchestrate the cache steps in order and write the GitHub Actions summary.
- `lib/cache/substituter.sh`: Run proxy/main.py on the CI runner so previous uploads are reused, not rebuilt.
- `lib/nix/import-dir.nix`: Recursively import all .nix files under a directory. There are no special filenames: every .nix file is a module/fragment. Entrypoints that must not be auto-imported live outside scanned module dirs.
- `lib/nix/stylix-theme.nix`: Shared Stylix palette (scheme + polarity + accent) for system, user and root.

## Binary cache proxy

- `proxy/config.py`
- `proxy/ghcr.py`
- `proxy/index.py`
- `proxy/main.py`: Split from cmspam/nixcache-oci @ 838bed6046ff2f0428b49485ebd07269cd0fc399, which ships proxy/main.py as a single file. To re-sync, fetch that file and re-apply the split across config.py / ghcr.py / index.py / server.py.
- `proxy/server.py`

## Workflows

- `.github/workflows/auto-update.yml`: Update flake inputs
- `.github/workflows/gc-cache.yml`: Garbage collect binary cache
- `.github/workflows/pr-check.yml`: Validate PR
- `.github/workflows/prune-todo.yml`: Prune TODO
- `.github/workflows/publish-cache.yml`: Publish binary cache
- `.github/workflows/update-wiki.yml`: Update Wiki

## Local generation

On NixOS (no `python3` on PATH by default):

```bash
nix shell nixpkgs#python3 --command bash scripts/generate-wiki.sh /tmp/wiki-out
```

On a machine with `python3` already available (e.g. GitHub Actions `ubuntu-latest`):

```bash
bash scripts/generate-wiki.sh /tmp/wiki-out
```

The workflow commits with `[skip ci]` so a wiki update cannot trigger another run.

---

[← Home](Home)

_Generated automatically by `scripts/generate-wiki.sh`; do not edit manually._
