<div align="center">

<h1>RSSHub Auto Update</h1>

<p>Automated daily updates for Docker Compose deployments of RSSHub — pulls new images, waits for health checks, rolls back images on failure, and alerts via Bark only when attention is needed.</p>

[![CI][badge-ci]][ci-url]
[![License: MITNC-1.1][badge-license]](./LICENSE)
![Linux + systemd][badge-platform]
![Python 3.9+][badge-python]
![Docker Compose v2+][badge-compose]

<p><strong>English</strong> | <a href="./README.zh-CN.md">简体中文</a></p>

<p>
  <a href="#how-it-works">Workflow</a> ·
  <a href="#setup-with-an-ai-agent-recommended">AI Agent Setup</a> ·
  <a href="#manual-installation">Install</a> ·
  <a href="#daily-commands">Commands</a> ·
  <a href="#privacy-and-security">Privacy</a> ·
  <a href="#troubleshooting">Troubleshooting</a>
</p>

</div>

---

## Why Use It

- **Atomic whole-project updates:** Checks RSSHub and sibling services in the same Compose project (such as Redis and Browserless) once a day (default `04:00` `Asia/Shanghai`, with up to 5 minutes of random delay). Restarts nothing if no image changed.
- **Health-check-gated image rollback:** Waits up to 300 seconds for Compose health checks after recreating services. If `up` fails, restores the previous image IDs using a local `rollback.json` override (`pull_policy: never`) and waits for health again.
- **Low-noise Bark alerts:** Stays silent on success, no-op checks, and single lock skips. Sends one redacted summary per failure, plus a warning if lock contention skips 3 consecutive runs (repeating every 7 additional skips).
- **Scoped image cleanup:** Tracks displaced backup tags and sweeps only untagged, unused images whose startup fingerprint matches the project's own images. Never runs `docker image prune` or `docker system prune`.
- **Zero third-party Python dependencies:** Single-file updater using only the Python 3.9+ standard library and the exact interpreter path that ran the installer.
- **Hardened setup & runtime:** Pins `updater.py` and `SHA256SUMS` to a single commit on install, validates running container env vars against Compose/`.env` (printing field names only on drift), and stores Bark keys with mode `0600`.

> [!WARNING]
> **Rollback restores images only, not volume data.** If a new upstream release modifies Redis or other persistent data formats, rolling back the image may not recover the data. Keep your own backups. This tool is an updater, not an uptime monitor — power loss, network outages, or Bark downtime prevent alert delivery.

## How It Works

```mermaid
flowchart TD
    T["systemd timer<br/>(daily, up to 5 min delay)"] --> L{"Project & optional<br/>Cookie Sync locks"}
    L -- Busy --> S["Increment skip count<br/>(warn at 3, then every +7)"]
    L -- Acquired --> P["Pre-check health, snapshot<br/>IDs & set backup tags"]
    P --> D["docker compose pull<br/>(20 min timeout)"]
    D -- Pull fails --> N["Bark failure alert<br/>(no recreate)"]
    D -- OK --> C{"Any image ID<br/>changed?"}
    C -- No --> K["Scoped cleanup<br/>(if enabled)"]
    C -- Yes --> U["compose up -d --pull never<br/>--wait --wait-timeout 300"]
    U -- Healthy --> K
    U -- Fails --> R["Rollback via rollback.json<br/>(pull_policy: never)"]
    R --> N
    K --> E(["Done (silent)"])
```

## Setup with an AI Agent (Recommended)

Paste this into your AI agent (Antigravity, Codex, Cursor, etc.):

```text
Please read https://raw.githubusercontent.com/Jaaayden/rsshub-auto-update/main/docs/agent-setup.md and help me install and verify rsshub-auto-update safely.
```

If you already cloned this repository, point your agent to [`docs/agent-setup.md`](./docs/agent-setup.md).

## Manual Installation

### Prerequisites

| Requirement | Minimum | Notes |
| --- | --- | --- |
| OS & init | Linux with systemd | Checks `/run/systemd/system`; requires `root` / `sudo` |
| Python | 3.9+ | Standard library only; installer records its exact `sys.executable` |
| Docker & Compose | Docker Compose v2+ | Must support `--wait-timeout`, `--pull`, and `config --hash` |
| System tools | `curl`, `flock`, `systemctl`, `systemd-analyze` | `git` is optional (used as fallback if GitHub API is rate-limited) |
| RSSHub stack | Already running & healthy | `rsshub`, `redis`, and `browserless` services must define health checks; no `build:`, extra `profiles`, or scaled replicas |
| Notifications | [Bark](https://bark.day.app/) HTTPS URL | Format: `https://api.day.app/<device-key>` (no query, fragment, or userinfo) |

> [!NOTE]
> Runtime output and Bark notification text produced by `install.sh` and `updater.py` are currently in Simplified Chinese.

### Quick Start

1. Run the installer on the server:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/Jaaayden/rsshub-auto-update/main/install.sh | sudo bash
   ```
   You will be prompted to enter your Bark HTTPS URL with hidden input via `/dev/tty`. Installation does **not** trigger an immediate update, does **not** send a test notification, and does **not** change the server timezone.
2. If auto-discovery finds zero or multiple RSSHub Compose projects, re-run with explicit `--project` and `--compose-file` flags as prompted.
3. Verify the scheduled timer (read-only):
   ```bash
   sudo rsshub-auto-update status rsshub
   ```
   Replace `rsshub` with your Compose project name.

<details>
<summary><strong>Unattended &amp; multi-server deployment (flags, pinned ref, updating settings)</strong></summary>

Store the Bark HTTPS URL in a root-only file (`chmod 0600`) such as `/root/bark-url`. Never put a real key in a Git repository or directly in CLI arguments.

```bash
curl -fsSL https://raw.githubusercontent.com/Jaaayden/rsshub-auto-update/main/install.sh | sudo bash -s -- \
  --project rsshub \
  --compose-file /root/rsshub/docker-compose.yml \
  --time 04:00 --timezone Asia/Shanghai \
  --bark-url-file /root/bark-url
```

| Flag / Env | Description |
| --- | --- |
| `--project` | Compose project name (required when passing `--compose-file`) |
| `--compose-file` | Absolute path to Compose file (repeatable; preserves order; working dir comes from the first file) |
| `--time` / `--timezone` | Daily run time (`HH:MM`) and IANA timezone (default: `04:00` / `Asia/Shanghai`) |
| `--bark-url-file` | File containing the Bark HTTPS URL; omits `/dev/tty` prompt for unattended installs |
| `--prune` / `--no-prune` | Enable or disable post-update leftover image cleanup (default: enabled) |
| `RSSHUB_AUTO_UPDATE_REF` | Branch, tag, or full 40-char commit SHA (place **after** `sudo`, e.g. `sudo RSSHUB_AUTO_UPDATE_REF=<commit> bash`) |

Re-running the installer keeps existing Bark, schedule, timezone, and prune settings unless explicitly overridden, and updates the shared `updater.py` used by all projects on that host.

```bash
# Example: change schedule only
curl -fsSL https://raw.githubusercontent.com/Jaaayden/rsshub-auto-update/main/install.sh | sudo bash -s -- --time 05:30 --timezone Asia/Shanghai

# Example: batch rollout after distributing /root/bark-url securely
for host in server-a server-b; do
  ssh "root@$host" 'curl -fsSL https://raw.githubusercontent.com/Jaaayden/rsshub-auto-update/main/install.sh | bash -s -- --bark-url-file /root/bark-url'
done
```

</details>

<details>
<summary><strong>Rollback, lock handling &amp; image cleanup details</strong></summary>

- **Manual recovery:** If automatic rollback fails, inspect `docker compose ps`, then restore the saved pre-update image IDs using `/var/lib/rsshub-auto-update/<project>/rollback.json`:
  ```bash
  docker compose -p <project> -f /path/to/docker-compose.yml \
    -f /var/lib/rsshub-auto-update/<project>/rollback.json up -d --pull never --wait
  ```
  To pause scheduled attempts while an upstream image is broken: `sudo systemctl stop rsshub-auto-update@<project>.timer`.
- **Cookie Sync lock:** If `/etc/rsshub-cookie-sync/config.json` exists (or `/usr/local/sbin/rsshub-cookie-sync-apply` is present), updates also acquire `deployment.lock_file`. Missing or unparseable lock configuration stops the run safely.
- **Two-tier image cleanup (enabled by default):**
  1. Displaced backup images previously tagged `rsshub-auto-update-backup/<project>/<service>:previous` are removed only after a successful or no-change run and only if no repository tag still points to them. (Service/project names with characters disallowed by Docker are normalized with a 6-char SHA-1 suffix.)
  2. A scoped sweep finds untagged images not used by any container (including stopped ones), not protected as running or rollback targets, not layer-identical duplicates of in-use images, and matching the `(WorkingDir, Entrypoint, Cmd)` fingerprint of a project image.
  - Cleanup failures never fail the update itself. Uninstalling preserves backup tags; inspect with `docker image ls 'rsshub-auto-update-backup/*'` and delete manually with `docker image rm` if desired.
- **Timeouts:** `docker compose pull` times out at 20 minutes (`1200s`), other Docker/Compose commands default to 10 minutes (`600s`), `up --wait-timeout` is `300s`, the systemd update service timeout is `45min`, and the failure notification unit timeout is `5min`.

</details>

<details>
<summary><strong>Bark notification behavior &amp; limits</strong></summary>

- **Triggers:** Pre-check, pull, update, and rollback failures (including when rollback succeeds), systemd timeout or abnormal exit (`OnFailure`), and repeated lock skips (3rd consecutive skip, then every +7 skips: `3, 10, 17, 24, ...`).
- **Payload:** Hostname, project name, stage, UTC timestamp, rollback outcome, and the `journalctl` command. Never sends raw stderr or environment variables.
- **Delivery:** HTTPS POST JSON with TLS verification and redirects disabled (`NoRedirect`); 10 s timeout, up to 2 retries after 5 s and 20 s. A lost response during retry may produce a duplicate push.
- **Deduplication:** Writes a `0600` `notified-<id>` marker before sending so the main service and `OnFailure` unit do not double-alert. If all retries fail, the claim is released so `OnFailure` gets one more delivery round. Keeps the latest 20 markers per project.
- **Failure handling:** Bark delivery errors only log a redacted notice locally; they never recurse or change the update exit code.

</details>

## Daily Commands

Replace `rsshub` with your Compose project name.

| Goal | Command |
| --- | --- |
| Run an update now | `sudo rsshub-auto-update run rsshub` |
| Check timer and service status | `sudo rsshub-auto-update status rsshub` |
| View recent logs (last 100 lines) | `sudo rsshub-auto-update logs rsshub` |
| Send a Bark test notification | `sudo rsshub-auto-update test-notify rsshub` |
| Preview leftover images to prune | `sudo rsshub-auto-update prune rsshub` |
| Delete listed leftover images | `sudo rsshub-auto-update prune rsshub --yes` |
| Uninstall the auto-updater | `sudo rsshub-auto-update uninstall rsshub` |

Uninstall refuses to run while an update service is active so `compose up` is never interrupted mid-flight. It is idempotent and preserves containers, Compose files, images, volumes, and backup tags; removing the last project also removes the shared script, launcher, and `@.service` templates.

## Privacy and Security

All configuration and runtime state stay local on the server. There is no telemetry and no unsolicited network traffic outside Docker pulls, GitHub downloads during installation, and Bark alerts on failure/warning (or explicit `test-notify`).

| Path | Mode | Contents &amp; Boundary |
| --- | --- | --- |
| `/etc/rsshub-auto-update/<project>.json` | `0600` (dir `0700`) | Project config including Bark HTTPS URL with device key — **local only, never share or commit** |
| `/var/lib/rsshub-auto-update/<project>/` | dir `0700` | `run.json`, `previous-images.json`, `rollback.json`, `stale-images.json`, `skipped.json`, lock files, `notified-*` (`0600`, latest 20) |
| `/usr/local/lib/rsshub-auto-update/updater.py` | `0755` (dir `0755`) | Shared updater script used by all installed projects |
| `/usr/local/bin/rsshub-auto-update` | `0755` | CLI wrapper invoking the installer's Python path |
| `/etc/systemd/system/rsshub-auto-update*` | `0644` | Update service template, `OnFailure` service template, and per-project timer |

- **Environment isolation:** Only `PATH`, `HOME`, `LANG`, `DOCKER_HOST`, `DOCKER_CONTEXT`, `DOCKER_CONFIG`, `DOCKER_TLS_VERIFY`, and `DOCKER_CERT_PATH` are passed through to `docker` / `docker compose`.
- **No secret leakage in diagnostics:** Environment drift checks print variable **names only**. On command failure, only the exit code and the last 10 stderr lines (URL credentials stripped by `redact()`, 300 chars/line) go to local `journalctl` — never to Bark.
- **No unsolicited test push:** Installation verifies the URL syntax locally (`https://`, no userinfo/query/fragment, non-empty path) without sending a test notification.
- **Integrity verification scope:** `install.sh` pins `updater.py` and `SHA256SUMS` to one commit and verifies SHA-256 to catch corrupted or mixed downloads. This is **not** an independent publisher signature; the trust boundary is this repository over GitHub HTTPS.

## Troubleshooting

| Symptom | Likely Cause | Action |
| --- | --- | --- |
| Bark says update failed, rollback succeeded | Upstream image failed pull or health check | Run `sudo rsshub-auto-update logs <project>`. Service is still healthy on the old image; pause timer if upstream stays broken. |
| Bark says update failed, rollback failed | Container/data incompatibility or Docker error | Inspect `docker compose ps` and `logs`, then follow [manual recovery](docs/technical.md#手动恢复). Do **not** wipe data volumes. |
| Cannot read `/dev/tty` during install | Non-interactive shell / CI / SSH without TTY | Write the Bark URL to a `0600` file and pass `--bark-url-file /root/bark-url`. |
| Env mismatch error on install (field names only) | Running container has vars missing from Compose/`.env` | Restore those variables into `.env` or `env_file` (do not pass ad-hoc shell vars) and re-run install. |
| Cannot resolve commit in `install.sh` | GitHub API unauthenticated limit (60 req/hr) | Install `git` (enables `git ls-remote` fallback), retry later, or pass `RSSHUB_AUTO_UPDATE_REF=<full-commit>`. |
| Repeated lock skip warning | Overlapping update or Cookie Sync lock held | Check `sudo rsshub-auto-update status <project>` and Cookie Sync status; warning resets once the lock clears. |
| Rejected for `build:`, `profiles`, or replicas | Unsupported Compose feature | Use prebuilt images with health checks, default-enabled services, standard `.env`/`env_file`, local Docker context, and 1 replica per service. |

## Documentation

- [`docs/agent-setup.md`](./docs/agent-setup.md) — Executable setup and read-only verification playbook for AI agents (English).
- [`docs/technical.md`](./docs/technical.md) — Detailed internals, rollback, image cleanup rules, CLI flags, and manual recovery (Simplified Chinese).

## Contributing

Issues and pull requests are welcome — for larger changes, please open an issue first to discuss the approach. Do **not** include real Bark keys, Compose files, or server credentials in public issues or PRs; report security concerns privately instead.

<details>
<summary><strong>Development &amp; local checks</strong></summary>

CI (`.github/workflows/test.yml`) runs lint, unit tests across Python 3.9 and 3.13, and an isolated Docker integration test with mocked Bark responses:

```bash
python3 -m unittest discover -s tests -v
shellcheck install.sh tests/integration.sh
bash -n install.sh tests/integration.sh
ruff check --select E9,F updater.py tests
sha256sum -c SHA256SUMS          # macOS: shasum -a 256 -c SHA256SUMS
bash tests/integration.sh        # requires Docker; uses random isolated project names
```

Whenever `updater.py` changes, regenerate `SHA256SUMS`:

```bash
sha256sum updater.py > SHA256SUMS   # macOS: shasum -a 256 updater.py > SHA256SUMS
```

</details>

## Acknowledgements

- [RSSHub](https://github.com/DIYgod/RSSHub) — The self-hosted RSS generator this updater maintains.
- [Docker Compose](https://docs.docker.com/compose/) — Container orchestration, health-check waiting, and override-based rollbacks.
- [Bark](https://bark.day.app/) — Simple HTTPS push notification service for iOS.
- Built solely on the Python standard library (zero third-party runtime dependencies).

## License

Licensed under the [**MIT + No Capture License (`MITNC-1.1`)**](./LICENSE) (`SPDX-License-Identifier: LicenseRef-MITNC-1.1`, source-available — not OSI Open Source). Anyone except an Excluded Party may freely use, copy, modify, distribute, and use this software commercially, provided copyright, license notices, and Section 2 remain intact; AI labs that train on public works while applying asymmetric research restrictions or VIP gating are excluded from license rights and text-and-data-mining uses. Provided "as is", without warranty.

[badge-ci]: https://github.com/Jaaayden/rsshub-auto-update/actions/workflows/test.yml/badge.svg
[ci-url]: https://github.com/Jaaayden/rsshub-auto-update/actions/workflows/test.yml
[badge-license]: https://img.shields.io/badge/License-MITNC--1.1-red.svg
[badge-platform]: https://img.shields.io/badge/Platform-Linux%20%2B%20systemd-informational.svg
[badge-python]: https://img.shields.io/badge/Python-3.9%2B-3776AB.svg?logo=python&logoColor=white
[badge-compose]: https://img.shields.io/badge/Docker%20Compose-v2%2B-2496ED.svg?logo=docker&logoColor=white
