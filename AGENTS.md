# Repository Guidelines

Submerge is a small HTTP service that merges subscriptions from several upstream
panels, deduplicates links and serves them as raw lists, Mihomo YAML or a browser
page. It runs from source and ships as a read-only OCI image. Its only runtime
dependency is `qrcode`; keep that set minimal.

## Project Structure & Module Organization

- `submerge/server.py`: HTTP routes, response assembly, process startup and shutdown.
- `submerge/service.py`: fetching, merging, rewrites, metadata and rendering.
  Deployment settings are read from the environment when the module is imported.
- `submerge/config.py`: `ReloadingJSON`, validation and last-known-good reloads.
- `submerge/cli.py` and `__main__.py`: the `python -m submerge` entry point and the
  read-only `doctor` and `verify` commands, implemented in `submerge/diagnostics.py`.
  The root `submerge.py` is a compatibility launcher.
- `submerge/assets/`: browser template, translations and the default Mihomo profile.
  There is no frontend build step.
- `tests/`: unittest suites and synthetic data in `fixtures.py`.
- `scripts/`: `ci.py` (release and build policy used by the workflow) and
  `test_formats.sh` (live endpoint smoke test).
- `deploy/` (Quadlet, nginx), `examples/` (neutral configuration samples), `docs/`
  (configuration, deployment, development, diagnostics, HWID note), `Containerfile`,
  `Makefile`, `.github/` (workflow and Dependabot).

## Build, Test, and Development Commands

Use uv from the repository root. `requires-python` is `>=3.12`; `.python-version`
selects 3.12 for local runs and the CI `test` job. The runtime image uses the
Python pinned in `Containerfile`.

```bash
uv sync --locked
cp examples/sub_bases.example.json sub_bases.json
uv run --locked python -m submerge
```

Edit the copied configuration before fetching subscriptions. The default port is
`18080`; `/healthz` checks the HTTP process only. Locally the endpoint is
`/sub/<id>`; nginx exposes it as `/sub-merge/<id>`.

- `make check`: `lint` plus `test`.
- `make lint`: Ruff, format check and `bash -n` for shell scripts.
- `make format`: apply Ruff fixes and formatting.
- `make test`: run the unittest suite.
- `make image`: build `localhost/submerge:test` with Podman. It embeds the current
  `HEAD` as `BUILD_REVISION`, so commit first.
- `make test-image`: run the HTTP tests against an existing image and nginx.
- `uv run --locked python -m submerge doctor`: validate configuration files without
  any network requests. `verify` checks a public subscription URL.

Rebuild before testing image changes. Override `IMAGE=...` or `ENGINE=docker` as needed.
Keep dependency declarations in `pyproject.toml` and commit the matching `uv.lock`.

## Coding Style & Naming Conventions

Follow `.editorconfig`: four spaces for Python, two for HTML/JSON/YAML/TOML/Markdown,
and tabs for Makefile recipes. Use UTF-8, LF endings, and final newlines. Ruff
uses a 100-character line limit and checks pyflakes, `E4/E7/E9` and import ordering.
Use `snake_case` for modules/functions, `PascalCase` for classes, and
`UPPER_SNAKE_CASE` for constants.

The browser and Mihomo templates are rendered with `string.Template.safe_substitute`.
Placeholders look like `$NAME`; JavaScript `${...}` expressions pass through, but
`$$` collapses to `$`, so keep that in mind when editing scripts.

## Architecture Notes

- Raw responses are assembled completely and sent with an exact `Content-Length`.
  HTML, JSON and malformed base64 from an upstream are never passed through as a
  raw subscription. Responses are not cached.
- Sources are fetched concurrently in a shared pool of eight workers; merge order
  follows the configuration. Shared caches are guarded by locks.
- Sources, rewrites and metadata reload when their files change. An invalid edit
  keeps the last valid value and logs a warning; invalid initial configuration
  stops startup.
- The image runs as UID/GID 65532 with a read-only root filesystem, so the service
  must not need writable paths.

## Testing Guidelines

Use standard-library `unittest`, with `test_*.py` files and `test_*` methods.
Add regression tests for behavior changes in the matching suite:

- `test_config.py`: validation, reloads and recovery.
- `test_service.py`, `test_subscriptions.py`: negotiation, merging, expiry, rewrites,
  metadata and rendering, including WireGuard export.
- `test_amneziawg.py`: 3x-ui AmneziaWG decoding and browser copy/download.
- `test_diagnostics.py`: `doctor`, `verify` and safe metrics.
- `test_http.py`: the real HTTP process, local upstream fixtures and container tests.
- `test_ci.py`: documentation filtering, manual publication and release ordering.

`service.py` reads the environment at import, so tests patch module attributes or
start a subprocess with a controlled environment. No numerical coverage threshold
is configured. Use local upstream fixtures and synthetic data from `fixtures.py`.

Container tests need Linux host networking, temporary bind mounts and engine access.
They are skipped unless `SUBMERGE_TEST_IMAGE` and `SUBMERGE_TEST_NGINX_IMAGE` are
set; `make test-image` sets them and `CONTAINER_ENGINE` follows `ENGINE`. Run them
for changes affecting packaging, HTTP behavior, or nginx integration.

## Commit & Pull Request Guidelines

Commits use `feat:`, `fix:`, `perf:`, `refactor:`, `build:`, `ci:` and `docs:`
prefixes; Dependabot adds `build(deps):` and `build(deps-dev):`. Keep commits focused
and describe the resulting behavior. PR descriptions should explain the problem,
changes, and validation; link relevant issues and include screenshots for browser
UI changes. Keep CI green and prefer rebase merging for linear history, including
Dependabot updates.

Update `README.md` and the relevant page in `docs/` together with behavior changes.

## Releases & CI

The workflow runs for pull requests, `vX.Y.Z` / `vX.Y.Z-rc.N` tags and manual
requests. Pushing `main` does not start it. PRs that change only `README.md` and
`docs/` skip the image jobs; anything else, and every tag or manual run, builds and
tests native amd64 and arm64 images before publishing a multiarch manifest to GHCR.
Only the highest stable tag moves `stable`. Release tags are immutable: never move
or delete a pushed tag. Release policy lives in `scripts/ci.py` and is covered by
`tests/test_ci.py`. Do not push, tag or publish unless asked. Steps are in
`docs/deployment.md`.

## Dependencies & Supply Chain

Dependabot proposes weekly updates for Actions, the Containerfile and uv packages.
Pin GitHub Actions to full commit SHAs with a version comment, and base images to
digests. Keep the uv version in `.github/workflows/ci.yml` and `Containerfile`
aligned. Runtime dependencies use exact `==` pins. After a dependency, Actions or
base-image bump, run `make check`, and `make image test-image` when packaging is
affected.

## Security & Configuration

Never commit real upstream domains, credentials, or client profiles—even in tests.
Use example domains (`example.com`, `192.0.2.0/24`) and ignored local configuration:
`sub_bases.json`, `link_rewrites.json`, `sub_metadata.json`, `mihomo_[!t]*.yaml`,
`happ_*.json`, `v2raytun_*.json`, `.env*` and `local/` are git-ignored.

Logs, errors and diagnostics must not contain subscription IDs, tokens, upstream URLs,
query strings, User-Agents, client addresses, routing contents or raw exception
text; log exception types instead. Preserve this when adding messages.

`.dockerignore` is an allowlist: a new runtime file, such as an asset, reaches the
image only if you add it explicitly. Tests, docs and local configuration must stay
out. Preserve pinned Actions/base-image references and the tests before publication.
See `docs/deployment.md` for Quadlet deployment and release procedures.
