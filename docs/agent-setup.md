# `rsshub-auto-update` Setup Guide for AI Agents

This playbook instructs an AI agent (Antigravity, Codex, Cursor, etc.) on how to safely install and verify [`rsshub-auto-update`](https://github.com/Jaaayden/rsshub-auto-update) on a Linux server running RSSHub via Docker Compose.

## Agent Rules

- **Respond in the user's language.** Keep CLI flags, paths, and unit names verbatim.
- **Minimize back-and-forth.** Auto-discover host prerequisites and Compose project labels first, then collect remaining choices in **one concise message**.
- **Strict security & privacy boundary:**
  - **Never ask the user to paste their Bark HTTPS URL or device key into chat.**
  - **Never read, print, `cat`, echo, log, or commit** `/etc/rsshub-auto-update/*.json`, any `--bark-url-file`, `.env` values, or raw container `Env` variables.
  - **Never run `test-notify`, `run`, or `prune --yes`** during setup — perform read-only verification only.
  - Do not modify containers, Compose files, data volumes, or server timezone unless the user explicitly asks you to.
- **Runtime note:** CLI messages and Bark push text from `install.sh` and `updater.py` are currently in Simplified Chinese.

---

## Step 1: Check Prerequisites (Read-Only)

Run these checks on the target Linux host:

```bash
uname -s
test -d /run/systemd/system && echo "systemd: ok" || echo "systemd: missing"
python3 --version
for cmd in docker curl flock systemctl systemd-analyze git; do
  command -v "$cmd" >/dev/null && echo "$cmd: ok" || echo "$cmd: missing"
done
docker compose up --help | grep -E -- '--wait-timeout|--pull'
```

Requirements verified by the installer:
- Linux with systemd (`/run/systemd/system`) and `root` / `sudo` access.
- Python `3.9+` (stdlib only; the exact `sys.executable` path is recorded in the timer/service).
- Docker Compose v2+ supporting `--wait-timeout`, `--pull`, and `config --hash`.
- `curl`, `flock`, `systemctl`, and `systemd-analyze` (`git` is optional, used as a fallback if GitHub API hits its 60 req/hr unauthenticated limit).

If any hard requirement is missing, stop and tell the user exactly what to install.

---

## Step 2: Detect Running RSSHub Projects (No Secrets)

List running containers and Compose labels **without inspecting `Env` values or reading `.env`**:

```bash
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Label "com.docker.compose.project"}}\t{{.Label "com.docker.compose.project.working_dir"}}\t{{.Label "com.docker.compose.project.config_files"}}'
```

Verify the target project fits supported boundaries:
- Prebuilt images only (no `build:`).
- Default-enabled services only (extra `profiles` are ignored).
- Single replica per service (no `scale != 1` or `deploy.replicas != 1`).
- Health checks configured on `rsshub`, `redis`, and `browserless`.
- Local Docker context (not a remote Docker context) and standard `.env` / `env_file` (no custom `--env-file`).
- Optional interoperability: if `/etc/rsshub-cookie-sync/config.json` or `/usr/local/sbin/rsshub-cookie-sync-apply` exists, note that `updater.py` will also acquire `deployment.lock_file` and stop if that config is invalid.

---

## Step 3: Collect Choices in One Batch

Ask the user once for only what cannot be auto-discovered:
1. **Project & Compose files** (only if auto-discovery found 0 or multiple RSSHub projects): exact `--project` name and ordered absolute paths for `--compose-file`.
2. **Schedule** (defaults: `04:00` and `Asia/Shanghai`, up to 5 min random delay, `Persistent=false`).
3. **Post-update image cleanup** (`--prune`, default enabled, or `--no-prune`).
4. **Ref pinning** (optional): default `main`, or a specific tag / 40-char commit SHA via `RSSHUB_AUTO_UPDATE_REF`.
5. **Safe Bark URL input method** (do **not** ask for the URL itself):
   - **Option A (interactive):** The user runs the install command directly in their own terminal so `/dev/tty` reads the Bark URL with hidden input.
   - **Option B (unattended file):** The user saves the Bark HTTPS URL locally into a root-only `0600` file (for example `/root/bark-url`) and tells you only the **file path**.

---

## Step 4: Install

Run the installer with the confirmed flags (never pass the Bark URL as a CLI argument):

- **Option A — user runs in their own terminal (hidden `/dev/tty` prompt):**
  ```bash
  curl -fsSL https://raw.githubusercontent.com/Jaaayden/rsshub-auto-update/main/install.sh | sudo bash -s -- \
    --time 04:00 --timezone Asia/Shanghai
  ```
- **Option B — unattended with a `0600` file path supplied by the user:**
  ```bash
  curl -fsSL https://raw.githubusercontent.com/Jaaayden/rsshub-auto-update/main/install.sh | sudo bash -s -- \
    --project <PROJECT> \
    --compose-file /absolute/path/to/docker-compose.yml \
    --time 04:00 --timezone Asia/Shanghai \
    --bark-url-file /root/bark-url
  ```
- To pin a specific branch, tag, or full 40-character commit SHA, place `RSSHUB_AUTO_UPDATE_REF` **after** `sudo`:
  ```bash
  curl -fsSL https://raw.githubusercontent.com/Jaaayden/rsshub-auto-update/main/install.sh | sudo RSSHUB_AUTO_UPDATE_REF=<FULL_COMMIT> bash -s -- --bark-url-file /root/bark-url
  ```

Note:
- `install.sh` fetches `updater.py` and `SHA256SUMS` from the same resolved commit and checks SHA-256 (integrity check against corrupted/mixed downloads, not an independent publisher signature).
- Installation does **not** run an immediate update, does **not** send a test notification, and does **not** modify the host timezone.
- Re-running the installer keeps existing Bark, time, timezone, and prune settings unless explicitly overridden.

---

## Step 5: Read-Only Verification

Run only read-only checks (never `cat` the config JSON):

```bash
sudo stat -c '%a %U:%G' /etc/rsshub-auto-update/<PROJECT>.json   # expect: 600 root:root
sudo rsshub-auto-update status <PROJECT>
sudo systemctl list-timers 'rsshub-auto-update@*' --no-pager
sudo rsshub-auto-update prune <PROJECT>                          # read-only listing; omit --yes
```

Confirm:
- Config file mode is `600`.
- `rsshub-auto-update@<PROJECT>.timer` is enabled and shows the next scheduled run.
- Do **not** run `test-notify`, `run`, or `prune --yes`. Tell the user they can optionally test Bark themselves with `sudo rsshub-auto-update test-notify <PROJECT>`.
- If Option B created a temporary file like `/root/bark-url`, remind the user they may remove it now that the value is saved in `/etc/rsshub-auto-update/<PROJECT>.json` (`0600`) — unless they want to keep it for re-installs.

---

## Step 6: Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `无法安全读取终端；无人值守安装请提供 --bark-url-file` | Non-interactive shell / no TTY | Switch to Option A (user's own TTY) or Option B (`0600` file + `--bark-url-file`). |
| `无法解析 ... 对应的 commit` | GitHub API rate limit (60 req/hr) | Install `git` (enables `git ls-remote` fallback), retry later, or pin `RSSHUB_AUTO_UPDATE_REF=<full-commit>`. |
| `请使用 --project NAME --compose-file ...` | 0 or multiple RSSHub projects detected | Pass explicit `--project` and ordered absolute `--compose-file` paths. |
| `服务 ... 的运行环境与 Compose/.env 不一致（字段：...）` | Running container has env vars absent from Compose/`.env` | Restore those named variables into `.env` or `env_file` (do **not** inspect or echo secret values in chat) and re-run install. |
| `仅支持镜像部署` / `服务缺少健康检查` | `build:` directive or missing healthcheck | Ensure prebuilt images and health checks on `rsshub`, `redis`, and `browserless`. |
| `Bark 地址必须是包含设备密钥的 HTTPS 地址` | Malformed URL (http, userinfo, query, fragment, or empty path) | Have the user fix the URL to `https://host/<device-key>` locally without sharing it in chat. |
| `无法解析 Cookie Sync deployment.lock_file` / `检测到 Cookie Sync，但配置缺失` | Cookie Sync detected without valid lock path | Fix `/etc/rsshub-cookie-sync/config.json` before installing. |
| `config-hash` mismatch notice (not an error) | Cosmetic hash difference after env check passed | Safe to proceed; future updates follow the current Compose file. |

---

## Step 7: Final Summary

Report concisely (never printing secret values):
- Installed project name and Compose file path(s)
- Config path (`/etc/rsshub-auto-update/<PROJECT>.json`) and verified mode (`600`)
- Schedule (`time`, `timezone`, up to 5 min random delay) and prune setting
- Next timer run time from `systemctl list-timers`
- Optional manual command the user can run anytime:
  ```bash
  sudo rsshub-auto-update test-notify <PROJECT>
  ```
