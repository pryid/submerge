<div align="center">

# 🌊 Submerge

**One subscription link for all your VPN panels.**

Merges subscriptions from several upstream panels into a single deduplicated feed
and serves it in the format each client understands.

[![Release](https://img.shields.io/github/v/tag/pryid/submerge?label=release&color=2ea44f)](https://github.com/pryid/submerge/tags)
[![Python](https://img.shields.io/badge/python-3.12%2B-3776ab?logo=python&logoColor=white)](.python-version)
[![Image](https://img.shields.io/badge/ghcr.io-pryid%2Fsubmerge-2496ed?logo=docker&logoColor=white)](https://github.com/pryid/submerge/pkgs/container/submerge)
[![Podman Quadlet](https://img.shields.io/badge/deploy-Podman%20Quadlet-892ca0?logo=podman&logoColor=white)](docs/deployment.md)
[![Arch](https://img.shields.io/badge/arch-amd64%20%7C%20arm64-555)](docs/deployment.md#publish-the-image)
[![License: 0BSD](https://img.shields.io/badge/license-0BSD-blue)](LICENSE)

[Quick start](#-quick-start) ·
[Features](#-features) ·
[Formats](#-formats-and-client-detection) ·
[Deployment](#-production-deployment) ·
[Documentation](#-documentation)

</div>

---

## ✨ Why Submerge

You run several servers, each with its own panel and its own subscription URL.
Users should not have to add four links and track four quotas. Submerge sits in
front of your panels and gives every user **one** link:

```mermaid
flowchart LR
    subgraph CL["Clients"]
        A["📱 Happ · v2RayTun<br/>Shadowrocket · Streisand"]
        B["🖥 Mihomo · Clash<br/>Koala · FlClash"]
        C["🌐 Browser"]
    end

    N["nginx<br/>/sub-merge/{id}"]
    S["<b>Submerge</b><br/>merge · dedupe · rewrite"]

    subgraph UP["Upstream panels"]
        U1["Panel DE<br/>/sub/{id}"]
        U2["Panel FR<br/>/sub/{id}"]
        U3["Panel NL<br/>custom path"]
    end

    A --> N
    B --> N
    C --> N
    N --> S
    S --> U1
    S --> U2
    S --> U3
```

Every request fetches all sources concurrently, merges them in configuration
order, and renders the result as a raw subscription, a Mihomo profile or a
browser page. Nothing is stored or cached: the panels stay the source of truth.

## 🚀 Features

**Merging**

- 🔗 Combines any number of sources; duplicates are removed, source order is kept.
- 🧩 Accepts plaintext and standard/URL-safe base64 URI lists, including custom
  upstream paths such as `https://host/feed?token={id}`.
- ⚡ Fetches sources concurrently (shared pool of eight workers) with a per-request timeout.
- 🛟 Partial mode serves what is available when a source is down; strict mode
  (`ALLOW_PARTIAL=0`) returns `502` instead.
- 🔒 Never passes an upstream HTML, JSON or error page off as a subscription.

**Traffic, quota and expiry**

- 📊 Aggregates `Subscription-Userinfo` across all successful sources.
- ⏳ Reports the nearest expiry, a conservative hint for clients.
- 🧮 Shows per-source usage, remaining quota and expiry on the browser page.

**Client support**

- 📲 Auto-detects the client by `User-Agent` or an explicit `?format=`.
- 🎯 Happ and v2RayTun receive their own metadata, announcements and routing profiles.
- 🛠 Mihomo/Clash clients get a ready-made YAML profile with a proxy provider
  pointing back to Submerge.

**Browser page**

- 🖼 Light and dark themes, English and Russian interface.
- 📷 QR code of the subscription URL and one-click import for popular apps on
  iOS, Android, Windows, macOS, Linux and TV.
- 📄 Copy and `.conf` download for **WireGuard** and **AmneziaWG** links, with an
  expandable configuration QR.

**Operations**

- 🔁 Hot reload: sources, rewrites and metadata are re-read when the files change.
  An invalid edit keeps the last valid configuration and logs a warning.
- 🩺 Built-in `doctor` and `verify` commands for read-only diagnostics.
- 🕵️ Privacy-minded logging: no subscription IDs, URLs, query strings, User-Agents
  or client addresses.
- 📦 Small read-only container image for `linux/amd64` and `linux/arm64`; the only
  runtime dependency is [`qrcode`](https://pypi.org/project/qrcode/).

**Link rewrites** — per-host rules to resolve a hostname to an IP, pin a fixed
address or override query parameters such as `sni`. They run before deduplication.

## ⚡ Quick start

You need [uv](https://docs.astral.sh/uv/getting-started/installation/); it will
fetch Python 3.12 if necessary.

```bash
git clone https://github.com/pryid/submerge.git
cd submerge

uv sync --locked
cp examples/sub_bases.example.json sub_bases.json
```

Edit `sub_bases.json` and list your upstream panels:

```json
[
  "https://de.example.com",
  "https://fr.example.com/custom/{id}",
  "https://nl.example.com/feed?token={id}"
]
```

A plain base URL means `<base>/sub/<id>`. Use a single `{id}` placeholder in the
path or query to choose a different location.

```bash
uv run --locked python -m submerge     # listens on :18080
```

```bash
curl localhost:18080/healthz                          # → ok
curl "localhost:18080/sub/<id>?format=base64"         # merged raw subscription
curl -A "mihomo/1.19" localhost:18080/sub/<id>        # Mihomo profile
curl -A "Mozilla/5.0" localhost:18080/sub/<id>        # browser page
```

Locally the endpoint is `/sub/<id>`. In production nginx exposes it as
`/sub-merge/<id>`. The legacy `python submerge.py` entry point still works.

## 🧭 Formats and client detection

Pick a format explicitly with `?format=…`, or let Submerge choose by `User-Agent`.
An explicit `format` always wins.

| Request | Response | Typical clients |
| --- | --- | --- |
| *(auto)* | Chosen by `User-Agent`, see below | — |
| `?format=html` | Browser page with QR codes and import buttons | Browsers |
| `?format=base64` | Raw base64 URI list | v2rayNG, Hiddify, NekoBox, sing-box, Karing… |
| `?format=happ` | Raw list plus Happ metadata and routing | Happ |
| `?format=v2raytun` | Raw list plus v2RayTun metadata and routing | v2RayTun |
| `?format=mihomo` | Mihomo/Clash YAML profile | Mihomo, Clash Verge, Stash, Koala, FlClash… |

With no explicit format, requests from known raw-list clients, Happ and v2RayTun
get a subscription body, browsers get HTML, recognised Mihomo/Clash clients get
YAML (switch off with `MIHOMO_AUTO=0`), and everything else gets raw base64.

The Mihomo profile is a template you can replace. It must contain `${PROVIDER_URL}`;
`${SUB_ID}` and `${PROFILE_TITLE}` are also available. See
[configuration → formats](docs/configuration.md#formats-and-templates).

## ⚙️ Configuration

Process settings come from environment variables; deployment data lives in JSON
files. The most useful options:

| Variable | Default | Purpose |
| --- | --- | --- |
| `SUB_BASES_FILE` | `/config/sub_bases.json` (image), `./sub_bases.json` (local) | Upstream list (required) |
| `SUB_LINK_REWRITES_FILE` | unset | Link rewrite rules |
| `SUB_METADATA_FILE` | `/config/sub_metadata.json` (image) | Titles, announcements and routing for Happ/v2RayTun |
| `LISTEN_HOST` / `LISTEN_PORT` | `0.0.0.0` / `18080` | Bind address |
| `TIMEOUT` | `10` | Seconds per upstream request |
| `ALLOW_PARTIAL` | `1` | Serve a merge when some sources fail |
| `PAGE_TITLE` | `Sub-merge` | Browser page title |
| `LOG_TIMINGS` | `0` | Per-source latency logs without secrets |

Neutral samples live in [`examples/`](examples/): upstream list, link rewrites
and Happ/v2RayTun metadata with routing profiles. The complete variable list,
merging semantics, expiry rules and WireGuard/AmneziaWG export are described in
the [configuration reference](docs/configuration.md).

## 🚢 Production deployment

Production runs from a ready-made OCI image published to GHCR. The server needs
only **Podman with Quadlet**, nginx and a few files; code, dependencies and default
templates are in the image.

```text
/etc/containers/systemd/submerge.container   ← deploy/submerge.container
/etc/submerge/sub_bases.json                 required
/etc/submerge/link_rewrites.json             optional
/etc/submerge/sub_metadata.json              optional
/etc/submerge/mihomo.yaml                    optional custom Mihomo template
```

```bash
sudo podman pull ghcr.io/pryid/submerge:stable
sudo systemctl daemon-reload
sudo systemctl start submerge.service
sudo systemctl enable --now podman-auto-update.timer
```

- The [Quadlet](deploy/submerge.container) joins your existing `main.pod`, runs as
  UID/GID `65532` with a read-only root filesystem and mounts `/etc/submerge`
  read-only at `/config`.
- The [nginx snippet](deploy/nginx-submerge.conf) maps `/sub-merge/<id>` to the
  internal `/sub/<id>` and **preserves the query string**, which `?format=` needs.
- `AutoUpdate=registry` follows `:stable`; pin an image digest to roll back.

Step-by-step setup, migration from `/opt/submerge`, updates and rollback are in
the [deployment guide](docs/deployment.md).

### Release images

CI checks the code, builds native amd64 and arm64 images, tests each one behind
nginx and only then publishes a single multiarch manifest.

| Git event | Image tags |
| --- | --- |
| Pull request | Checks only |
| Push to `main` | No workflow run |
| Release tag `vX.Y.Z` | `vX.Y.Z`, `sha-<commit>`; the highest release also moves `stable` |
| Prerelease tag `vX.Y.Z-rc.N` | Version and commit tags only |
| Manual run | Checks; optional publication from `main` or a release tag |

To release, push the branch and a new tag together; only the tag starts the workflow:

```bash
git tag v1.0.0
git push --atomic origin main v1.0.0
```

## 🩺 Diagnostics

Two read-only commands ship inside the image. Neither prints subscription URLs,
keys or routing contents.

```bash
# Validate configuration files as the service sees them (no network requests)
podman exec systemd-submerge python -m submerge doctor --require-routing happ

# Check the real public URL through nginx and TLS (URL is prompted, not echoed)
podman exec -it systemd-submerge python -m submerge verify --require-routing
```

Exit codes: `0` success, `1` failed checks, `2` invalid arguments. To measure
upstream latency, set `LOG_TIMINGS=1` and read one `timing` JSON record per
request from the journal. Details are in the [diagnostics guide](docs/diagnostics.md).

## 🧑‍💻 Development

```bash
uv sync --locked
make check        # Ruff, formatting, shell syntax and the unittest suite
make format       # apply Ruff fixes and formatting
make image        # build localhost/submerge:test with Podman
make test-image   # run the HTTP tests against the image and nginx
```

The project runs straight from source: no frontend build step, tests use only
the standard-library `unittest` and local upstream fixtures. Set `ENGINE=docker`
to use Docker instead of Podman. See [development and testing](docs/development.md).

## 🗂 Repository layout

| Path | Purpose |
| --- | --- |
| [`submerge/`](submerge/) | HTTP server (`server.py`), subscription logic (`service.py`), config loader and CLI |
| [`submerge/assets/`](submerge/assets/) | Browser template, translations and the default Mihomo profile |
| [`tests/`](tests/) | Unit, HTTP and container integration tests |
| [`deploy/`](deploy/) | Quadlet and nginx examples |
| [`examples/`](examples/) | Neutral JSON configuration samples |
| [`scripts/`](scripts/) | CI release policy and the live endpoint smoke test |
| [`docs/`](docs/) | Detailed guides |

## 📚 Documentation

| Guide | What is inside |
| --- | --- |
| [Configuration](docs/configuration.md) | Environment variables, sources, merging rules, rewrites, Happ/v2RayTun, formats, reload behavior |
| [Deployment](docs/deployment.md) | Image publication, Quadlet, nginx, migration, updates, rollback |
| [Diagnostics](docs/diagnostics.md) | `doctor`, `verify` and source latency logs |
| [Development](docs/development.md) | Setup, tests, CI, dependencies and code layout |
| [HWID proposal](docs/hwid.md) | Design note on device-limit forwarding (not implemented) |

## 🔐 Security

- Keep real upstream URLs, rewrite targets and client profiles out of the
  repository: use ignored local files or `/etc/submerge` on the server.
- `.dockerignore` is an allowlist, so only runtime inputs reach the image build.
- Logs and diagnostics contain no subscription tokens, URLs or raw exception text.
- Actions and base images are pinned by digest; Dependabot proposes weekly updates.

> [!NOTE]
> Submerge does not forward device identity (HWID) headers yet, so upstream panels
> with an enforced device limit may reject its requests. See the
> [HWID proposal](docs/hwid.md).

## 📄 License

Released under the [BSD Zero Clause License (0BSD)](LICENSE): use, copy, modify and
distribute the software for any purpose, with no attribution required.
