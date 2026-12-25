<div align="center">

<h1>RSSHub Auto Update</h1>

<p>给用 Docker Compose 部署的 RSSHub 加上每日自动更新：有新镜像就整套更新并等待健康检查，失败自动换回旧镜像，仅在需要处理时推送 Bark 通知。</p>

[![CI][badge-ci]][ci-url]
[![License: MITNC-1.1][badge-license]](./LICENSE)
![Linux + systemd][badge-platform]
![Python 3.9+][badge-python]
![Docker Compose v2+][badge-compose]

<p><a href="./README.md">English</a> | <strong>简体中文</strong></p>

<p>
  <a href="#工作流程">工作流程</a> ·
  <a href="#使用-ai-agent-安装推荐">AI Agent 安装</a> ·
  <a href="#手动安装">安装</a> ·
  <a href="#日常命令">命令</a> ·
  <a href="#隐私与安全">隐私与安全</a> ·
  <a href="#常见问题与排错">排错</a>
</p>

</div>

---

## 为什么选它

- **整套原子更新：** 每天检查 RSSHub 及同一 Compose 项目里的 Redis、Browserless 等默认服务（默认北京时间 `04:00`，最多随机延后 5 分钟）；没有任何镜像变化时不重启。
- **健康检查门禁与镜像回退：** 重建后等待 Compose 健康检查最多 300 秒；若失败，使用本地 `rollback.json` 覆盖文件（`pull_policy: never`）恢复原镜像 ID 并再次等待就绪。
- **低噪 Bark 通知：** 更新成功、无新镜像、单次锁占用均不打扰；仅在失败时推送一条脱敏汇总，或连续因锁占用跳过 3 次时发送警告（此后每多跳过 7 次提醒一次）。
- **定向清理旧镜像：** 只处理被替换的备份标签以及启动指纹与本项目匹配的无标签未使用镜像，从不执行 `docker image prune` 或 `docker system prune`。
- **零第三方 Python 依赖：** 单文件更新器，仅依赖 Python 3.9+ 标准库，并固定使用安装时的 Python 解释器绝对路径。
- **更稳妥的安装校验：** 安装时将 `updater.py` 与 `SHA256SUMS` 固定到同一 commit 校验，核对运行中容器环境变量（仅输出不一致的字段名），Bark 地址以 `0600` 权限落盘。

> [!WARNING]
> **回退只恢复镜像，不恢复卷内数据。** 如果新版本修改了 Redis 等服务的数据格式，旧镜像可能无法直接恢复，请自行做好数据备份。本工具是更新器而非监控工具：断电、断网或 Bark 不可用时无法保证送达。

## 工作流程

```mermaid
flowchart TD
    T["systemd timer<br/>(每日定时，随机延后 ≤5 分钟)"] --> L{"项目锁与可选的<br/>Cookie Sync 锁"}
    L -- 锁占用 --> S["累加跳过次数<br/>(第 3 次告警，此后每 +7 次提醒)"]
    L -- 获取成功 --> P["健康检查、记录镜像 ID<br/>并更新备份标签"]
    P --> D["docker compose pull<br/>(超时 20 分钟)"]
    D -- 拉取失败 --> N["Bark 失败通知<br/>(不重建容器)"]
    D -- 成功 --> C{"镜像 ID 有变化?"}
    C -- 否 --> K["定向清理旧镜像<br/>(若已开启)"]
    C -- 是 --> U["compose up -d --pull never<br/>--wait --wait-timeout 300"]
    U -- 健康 --> K
    U -- 失败 --> R["用 rollback.json 回退镜像<br/>(pull_policy: never)"]
    R --> N
    K --> E(["完成 (静默)"])
```

## 使用 AI Agent 安装（推荐）

将下面这段提示词直接发给你的 AI Agent（Antigravity、Codex、Cursor 等）：

```text
请先阅读 https://raw.githubusercontent.com/Jaaayden/rsshub-auto-update/main/docs/agent-setup.md ，按其中的安全边界协助我安装并只读校验 rsshub-auto-update。
```

若本地已克隆仓库，可直接指向 [`docs/agent-setup.md`](./docs/agent-setup.md)。

## 手动安装

### 环境要求

| 依赖项 | 最低要求 | 说明 |
| --- | --- | --- |
| 系统与 init | Linux + systemd | 需存在 `/run/systemd/system` 及 `root` / `sudo` 权限 |
| Python | 3.9+ | 仅用标准库；定时任务记录安装时的 `sys.executable` 绝对路径 |
| Docker 与 Compose | Docker Compose v2+ | 需支持 `--wait-timeout`、`--pull` 与 `config --hash` |
| 系统命令 | `curl`、`flock`、`systemctl`、`systemd-analyze` | `git` 可选（GitHub API 限流时回退 `git ls-remote`） |
| RSSHub 部署 | 已正常运行且健康 | `rsshub`、`redis`、`browserless` 需配健康检查；不支持 `build:`、额外 `profiles` 或多副本缩放 |
| 通知服务 | [Bark](https://bark.day.app/) HTTPS 地址 | 形如 `https://api.day.app/你的密钥`（不含查询参数、锚点或认证信息） |

### 快速开始

1. 在服务器上执行安装命令：
   ```bash
   curl -fsSL https://raw.githubusercontent.com/Jaaayden/rsshub-auto-update/main/install.sh | sudo bash
   ```
   安装时会通过 `/dev/tty` 隐藏输入 Bark HTTPS 地址。装好后**不会**立刻更新、**不会**发送测试通知、**不会**修改服务器时区。
2. 若自动识别不到项目，或存在多个 RSSHub Compose 项目，按提示补充 `--project` 和 `--compose-file` 后重跑即可。
3. 只读查看定时任务状态（把 `rsshub` 替换为你的 Compose 项目名）：
   ```bash
   sudo rsshub-auto-update status rsshub
   ```

<details>
<summary><strong>无人值守与批量部署（参数、固定版本、修改配置）</strong></summary>

先把 Bark 地址写进只有 root 可读的文件（`chmod 0600`），例如 `/root/bark-url`。**不要把真实密钥写进 Git 仓库或命令行参数。**

```bash
curl -fsSL https://raw.githubusercontent.com/Jaaayden/rsshub-auto-update/main/install.sh | sudo bash -s -- \
  --project rsshub \
  --compose-file /root/rsshub/docker-compose.yml \
  --time 04:00 --timezone Asia/Shanghai \
  --bark-url-file /root/bark-url
```

| 参数 / 环境变量 | 说明 |
| --- | --- |
| `--project` | Compose 项目名（显式传 `--compose-file` 时必填） |
| `--compose-file` | Compose 文件绝对路径（可重复；保留顺序，工作目录取第一个文件所在目录） |
| `--time` / `--timezone` | 更新时间（`HH:MM`）与时区，默认 `04:00` / `Asia/Shanghai` |
| `--bark-url-file` | 存放 Bark HTTPS 地址的文件；适合无人值守安装，无需终端交互输入 |
| `--prune` / `--no-prune` | 开启或关闭更新成功后的旧镜像清理，默认开启 |
| `RSSHUB_AUTO_UPDATE_REF` | 分支、标签或完整 40 位 commit SHA（需写在 `sudo` **之后**，如 `sudo RSSHUB_AUTO_UPDATE_REF=<commit> bash`） |

重复运行安装器会保留已有的 Bark、时间、时区与清理设置（除非显式覆盖），并同步更新该机器上所有项目共用的 `updater.py`。

```bash
# 示例：仅修改更新时间与时区
curl -fsSL https://raw.githubusercontent.com/Jaaayden/rsshub-auto-update/main/install.sh | sudo bash -s -- --time 05:30 --timezone Asia/Shanghai

# 示例：先自行分发 /root/bark-url（0600）后批量安装
for host in server-a server-b; do
  ssh "root@$host" 'curl -fsSL https://raw.githubusercontent.com/Jaaayden/rsshub-auto-update/main/install.sh | bash -s -- --bark-url-file /root/bark-url'
done
```

</details>

<details>
<summary><strong>回退机制、锁协同与旧镜像清理细节</strong></summary>

- **手动恢复：** 自动回退失败时，先用 `docker compose ps` 检查容器状态，再在原命令末尾追加 `/var/lib/rsshub-auto-update/<项目名>/rollback.json` 恢复旧镜像：
  ```bash
  docker compose -p 项目名 -f /原来的/docker-compose.yml \
    -f /var/lib/rsshub-auto-update/项目名/rollback.json up -d --pull never --wait
  ```
  如果上游版本持续异常，可先暂停定时任务：`sudo systemctl stop rsshub-auto-update@项目名.timer`。
- **Cookie Sync 锁协同：** 若存在 `/etc/rsshub-cookie-sync/config.json`（或检测到 `/usr/local/sbin/rsshub-cookie-sync-apply`），更新前会同时获取 `deployment.lock_file`；配置缺失或无法解析时会安全停止。
- **两层定向清理（默认开启）：**
  1. 被新备份覆盖的旧镜像（原标签 `rsshub-auto-update-backup/项目/服务:previous`；含非法字符的名称会规整并附 6 位 SHA-1 短哈希）仅在更新成功或无更新后，且已无任何仓库标签指向时才会删除。
  2. 扫描无标签、未被任何容器（含已停止）使用、非当前运行或回退目标、非在用镜像同层重复条目，且 `(WorkingDir, Entrypoint, Cmd)` 指纹与本项目镜像一致的历史遗留镜像。
  - 清理失败不会导致更新失败。卸载时不会删除备份标签，如需清理可用 `docker image ls 'rsshub-auto-update-backup/*'` 查看后手动 `docker image rm`。
- **超时设置：** `docker compose pull` 超时 `1200s`（20 分钟），其他 Docker/Compose 调用默认 `600s`（10 分钟），`up --wait-timeout` 为 `300s`，systemd 更新服务超时 `45min`，失败通知服务超时 `5min`。

</details>

<details>
<summary><strong>Bark 通知机制与局限</strong></summary>

- **触发时机：** 更新前检查、拉取、更新与回退失败（含“更新失败但回退成功”）、systemd 超时或异常退出（`OnFailure`），以及连续因锁占用跳过（第 `3` 次起，此后每多 `7` 次提醒一次：`3, 10, 17, 24...`）。
- **通知内容：** 仅含主机名、项目名、阶段、UTC 时间、回退结果与查看日志命令；不包含原始错误或环境变量。
- **发送策略：** HTTPS POST JSON，校验证书且不跟随重定向（`NoRedirect`）；单次超时 10 秒，失败最多重试 2 次（间隔 5 秒、20 秒）。响应丢失后的重试可能造成重复送达。
- **去重机制：** 发送前创建 `0600` 的 `notified-<id>` 标记文件，避免主服务与 `OnFailure` 单元重复推送；若所有重试均失败则释放认领，让 `OnFailure` 再尝试一轮。每个项目仅保留最近 20 个标记。
- **异常隔离：** Bark 发送失败只在本地打印脱敏提示，不会递归告警，也不改变更新结果。

</details>

## 日常命令

下面的 `rsshub` 替换为你的 Compose 项目名。

| 我想…… | 命令 |
| --- | --- |
| 立即执行一次更新 | `sudo rsshub-auto-update run rsshub` |
| 查看定时任务与服务状态 | `sudo rsshub-auto-update status rsshub` |
| 查看最近 100 行日志 | `sudo rsshub-auto-update logs rsshub` |
| 发送一条 Bark 测试通知 | `sudo rsshub-auto-update test-notify rsshub` |
| 预览可清理的历史旧镜像（不删除） | `sudo rsshub-auto-update prune rsshub` |
| 确认删除列出的历史旧镜像 | `sudo rsshub-auto-update prune rsshub --yes` |
| 卸载自动更新 | `sudo rsshub-auto-update uninstall rsshub` |

更新任务正在运行时会拒绝卸载，避免中途打断 `compose up`。卸载可重复执行（幂等），且保留容器、Compose 文件、镜像、数据卷和备份标签；卸载最后一个项目时会一并移除共用的 `updater.py`、命令入口与 `@.service` 模板。

## 隐私与安全

所有配置和运行状态仅存本地。本工具无任何遥测上报；除安装时访问 GitHub、更新时拉取镜像，以及失败/告警（或手动执行 `test-notify`）时请求 Bark 外，不发起其他联网请求。

| 路径 | 权限 | 内容与边界 |
| --- | --- | --- |
| `/etc/rsshub-auto-update/<项目名>.json` | `0600`（目录 `0700`） | 项目配置，**含 Bark 设备密钥**；仅存本地，严禁贴出或提交 |
| `/var/lib/rsshub-auto-update/<项目名>/` | 目录 `0700` | `run.json`、`previous-images.json`、`rollback.json`、`stale-images.json`、`skipped.json`、锁文件与 `notified-*`（`0600`，保留最近 20 个） |
| `/usr/local/lib/rsshub-auto-update/updater.py` | `0755`（目录 `0755`） | 共用更新器程序 |
| `/usr/local/bin/rsshub-auto-update` | `0755` | 命令行入口，调用安装时的 Python 解释器 |
| `/etc/systemd/system/rsshub-auto-update*` | `0644` | 更新服务模板、`OnFailure` 服务模板与各项目 timer |

- **环境变量白名单：** 仅向 `docker` / `docker compose` 传递 `PATH`、`HOME`、`LANG`、`DOCKER_HOST`、`DOCKER_CONTEXT`、`DOCKER_CONFIG`、`DOCKER_TLS_VERIFY` 和 `DOCKER_CERT_PATH`，避免终端敏感变量泄漏进插值。
- **诊断信息脱敏：** 安装时检测环境漂移只输出字段名、不输出值；命令失败时仅将退出码与脱敏后（去除 URL 凭据，每行截断 300 字符）的最后 10 行 stderr 写入本机 `journalctl`，**不会发往 Bark**。
- **不发送测试通知：** 安装仅在本地校验 Bark 地址格式（要求 `https://`、含路径且不含认证信息/查询参数/锚点），不会自动发送测试推送。
- **校验范围说明：** `install.sh` 将 `updater.py` 和 `SHA256SUMS` 固定到同一 commit 并做 SHA-256 校验，用于防范下载损坏或混用文件，**不是独立的发布者签名**；信任边界为本仓库与 GitHub HTTPS。

## 常见问题与排错

| 现象 | 常见原因 | 处理方式 |
| --- | --- | --- |
| 收到“更新失败”，但回退成功 | 新镜像拉取或健康检查失败 | 运行 `sudo rsshub-auto-update logs <项目名>` 排查。服务仍在旧版本健康运行；若上游持续异常可暂止 timer。 |
| 收到“更新失败”，且回退失败 | 容器/数据不兼容或 Docker 异常 | 先看 `docker compose ps` 和日志，按[手动恢复](docs/technical.md#手动恢复)处理，**不要清空数据卷**。 |
| 安装提示无法安全读取终端 | 非交互环境或无 TTY 的 SSH | 将 Bark 地址写入 `0600` 文件，加 `--bark-url-file /root/bark-url` 安装。 |
| 安装报运行环境与 Compose/.env 不一致 | 容器内含 Compose/.env 未声明的变量 | 按提示的字段名把变量补回 `.env` 或 `env_file` 后重跑（不会显示变量值）。 |
| `install.sh` 提示无法解析 commit | GitHub API 未认证限流（60 次/小时） | 安装 `git`（触发 `git ls-remote` 回退）、稍后重试，或设 `RSSHUB_AUTO_UPDATE_REF=<完整 commit>`。 |
| 收到“连续因操作锁跳过”警告 | 其他更新或 Cookie Sync 占用锁 | 查看 `sudo rsshub-auto-update status <项目名>` 与 Cookie Sync 状态；成功获取锁后计数自动清零。 |
| 提示不支持 `build:` / `profiles` / 多副本 | 超出当前支持范围 | 需使用带健康检查的现成镜像、默认启用服务、标准 `.env`/`env_file`、本地 Docker context 与单副本服务。 |

## 相关文档

- [`docs/agent-setup.md`](./docs/agent-setup.md) — 面向 AI Agent 的可执行安装与只读校验剧本（英文）。
- [`docs/technical.md`](./docs/technical.md) — 完整技术细节：安装器行为、回退与清理规则、命令行参数、手动恢复（简体中文）。

## 参与贡献

欢迎提交 Issue 反馈问题或建议；较大改动建议先开 Issue 讨论方案。**严禁**在公开 Issue 或 PR 中附带真实 Bark 密钥、Compose 配置或服务器凭据；涉及安全问题请私密联系维护者报告。

<details>
<summary><strong>开发与本地检查</strong></summary>

GitHub Actions（`.github/workflows/test.yml`）会在 Python 3.9 与 3.13 上运行单元测试、静态检查及基于模拟 Bark 的隔离 Docker 集成测试：

```bash
python3 -m unittest discover -s tests -v
shellcheck install.sh tests/integration.sh
bash -n install.sh tests/integration.sh
ruff check --select E9,F updater.py tests
sha256sum -c SHA256SUMS          # macOS: shasum -a 256 -c SHA256SUMS
bash tests/integration.sh        # 需要 Docker；仅操作随机命名的隔离测试项目
```

修改 `updater.py` 后必须重新生成 `SHA256SUMS`：

```bash
sha256sum updater.py > SHA256SUMS   # macOS: shasum -a 256 updater.py > SHA256SUMS
```

</details>

## 致谢

- [RSSHub](https://github.com/DIYgod/RSSHub) — 本工具负责自动更新的自托管 RSS 服务。
- [Docker Compose](https://docs.docker.com/compose/) — 提供容器编排、健康检查等待与覆盖文件回退能力。
- [Bark](https://bark.day.app/) — 简洁的 iOS HTTPS 推送服务。
- 仅依赖 Python 标准库，无任何第三方运行时依赖。

## 许可证

本项目采用 [**MIT + No Capture License（`MITNC-1.1`）**](./LICENSE)（`SPDX-License-Identifier: LicenseRef-MITNC-1.1`，源码可见协议，非 OSI 认证开源协议）。除被排除方外，个人与商业用户均可自由使用、复制、修改、分发和商用，只需保留版权声明、完整许可条款与第 2 条；在公开作品上训练通用模型同时实施不对称科研限制或 VIP 门控的 AI 实验室及其抓取/训练用途不在授权范围内。软件按“原样”提供，不附带任何担保。

[badge-ci]: https://github.com/Jaaayden/rsshub-auto-update/actions/workflows/test.yml/badge.svg
[ci-url]: https://github.com/Jaaayden/rsshub-auto-update/actions/workflows/test.yml
[badge-license]: https://img.shields.io/badge/License-MITNC--1.1-red.svg
[badge-platform]: https://img.shields.io/badge/Platform-Linux%20%2B%20systemd-informational.svg
[badge-python]: https://img.shields.io/badge/Python-3.9%2B-3776AB.svg?logo=python&logoColor=white
[badge-compose]: https://img.shields.io/badge/Docker%20Compose-v2%2B-2496ED.svg?logo=docker&logoColor=white
