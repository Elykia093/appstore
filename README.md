# 1Panel 私有应用商店

本仓库是面向个人使用的 [1Panel](https://github.com/1Panel-dev/1Panel) 本地应用商店，包含当前需要维护的 5 个应用模板，可同步到 1Panel 的本地应用目录后安装使用。

本仓库基于 [1Panel 官方应用商店](https://github.com/1Panel-dev/appstore) 的目录结构整理，不是官方应用源。安装前请自行确认镜像来源、端口、持久化目录和安全风险。

### 1Panel 私有应用商店收录标准：

- 当前实际需要维护的应用，不追求大而全
- 项目来源或镜像来源可公开追溯
- 能通过 Docker Compose 在 1Panel 本地应用中部署
- 支持数据库的应用优先使用 PostgreSQL
- 敏感配置只通过 1Panel 表单变量或运行环境注入，不写入仓库

## 应用列表

| 应用 | 类型 | 项目/镜像来源 | 存储口径 |
| --- | --- | --- | --- |
| [Anheyu](./apps/anheyu/README.md) | 博客与内容管理 | [项目来源](https://github.com/anzhiyu-c/anheyu-app) | PostgreSQL + Redis |
| [CLIProxyAPI](./apps/cpa/README.md) | AI CLI 代理 | [项目来源](https://github.com/router-for-me/CLIProxyAPI) | PostgreSQL |
| [Lsky Pro](./apps/lsky/README.md) | 图床 | [lsky-pro 镜像](https://github.com/walrus8364/lsky-pro/pkgs/container/lsky-pro) | PostgreSQL，可选 Redis |
| [New API](./apps/new-api/README.md) | 大模型网关与 AI 资产管理 | [项目来源](https://github.com/QuantumNous/new-api) | PostgreSQL |
| [AxonHub](./apps/axonhub/README.md) | AI 开发与管理平台 | [项目来源](https://github.com/looplj/axonhub) | PostgreSQL |

## 仓库结构

```text
.
├── data.yaml
├── apps/
│   └── <app>/
│       ├── data.yml
│       ├── logo.png
│       ├── README.md
│       └── <version>/
│           ├── data.yml
│           └── docker-compose.yml
├── mirror.sh
├── renovate.json
└── scripts/
    ├── appstore.py               # 统一命令入口
    ├── appstore_metadata.py      # 应用信息、镜像与版本解析
    ├── appstore_maintenance.py   # 模板校验、版本目录和 README 同步
    └── appstore_updates.py       # 上游更新检查与通知
```

- `data.yaml` 是应用商店根元数据，定义名称、标题和分类标签。
- `apps/<app>/data.yml` 是应用元数据，`apps/<app>/<version>/data.yml` 是版本表单配置。
- `apps/<app>/<version>/docker-compose.yml` 是 1Panel 安装时使用的编排模板。
- `mirror.sh` 只读取 `/opt/mirror-config.env`，用于按需替换镜像仓库前缀。
- `scripts/appstore.py` 是本地维护、CI 和 Renovate 共用的唯一 Python 命令入口，提供 `validate`、`sync`、`updates` 三个子命令。
- 其余三个 Python 文件是内部模块，分别管理公共数据与版本解析、校验与同步、更新检查与通知。

## 当前编排口径

| 应用 | 1Panel 版本目录 | 镜像 | 默认端口映射 | 持久化与配置 |
| --- | --- | --- | --- | --- |
| Anheyu | `1.9.6` | `anheyu/pro:1.9.6` | `8091:8091` | `./data`、`./themes`、`./static`、`./backup` |
| CLIProxyAPI | `8.1.16` | `eceasy/cli-proxy-api:v8.1.16` | `8317:8317` | `./config.yaml`、`./auths`、`./logs` |
| Lsky Pro | `2.1` | `ghcr.io/walrus8364/lsky-pro:latest` | `8000:80` | `./data:/var/www/html`，PostgreSQL/Redis/Admin/License 由环境变量注入 |
| New API | `1.0.0-rc.52` | `calciumion/new-api:v1.0.0-rc.52` | `3000:3000` | `./data`、`./logs`，PostgreSQL DSN 由环境变量注入 |
| AxonHub | `1.0.0-rc.5` | `looplj/axonhub:v1.0.0-rc.5` | `18090:8090` | `./config.yml`、`./data`，内置 `/health` 健康检查 |

说明：

- 版本目录必须写真实应用版本号，不使用 `latest` 作为目录名。
- 所有应用镜像都保留 digest pin，README 编排表只展示 tag，便于阅读。
- Lsky 的镜像公开 tag 只有 `latest`、`amd64`、`arm64`，所以 1Panel 版本目录写真实应用版本 `2.1`，compose 保留 `latest@sha256`。
- 仓库根目录 `.env` 只作为本地文件存在，不参与安装模板和镜像替换逻辑。

## 同步到 1Panel

默认 1Panel 安装目录为 `/opt/1panel`。如果你的安装目录不同，请调整 `LOCAL_APPS_DIR`。

```bash
#!/bin/bash
set -euo pipefail

GIT_REPO="https://github.com/Elykia093/appstore.git"
TMP_DIR="/opt/1panel/resource/apps/local/appstore-localApps"
LOCAL_APPS_DIR="/opt/1panel/resource/apps/local"

trap 'rm -rf "$TMP_DIR"' EXIT

rm -rf "$TMP_DIR"
git clone --depth=1 "$GIT_REPO" "$TMP_DIR"

cd "$TMP_DIR"
if [[ -f ./mirror.sh ]]; then
    chmod +x ./mirror.sh
    ./mirror.sh
fi
cd - >/dev/null

mkdir -p "$LOCAL_APPS_DIR"
for app_path in "$TMP_DIR/apps/"*; do
    [ -d "$app_path" ] || continue
    app_name="$(basename "$app_path")"
    rm -rf "$LOCAL_APPS_DIR/$app_name"
    cp -r "$app_path" "$LOCAL_APPS_DIR/$app_name"
done

echo "Sync completed."
```

同步完成后，在 1Panel 应用商店刷新本地应用列表。

## 镜像加速

`mirror.sh` 会读取 `/opt/mirror-config.env`，按需替换 `docker-compose.yml` 中的镜像仓库前缀。没有该文件时会直接跳过，不影响安装。

```ini
GHCR_ENABLE=true
GHCR_MIRROR=ghcr.io.mirror

QUAY_ENABLE=false
QUAY_MIRROR=quay.io.mirror

GCR_ENABLE=false
GCR_MIRROR=gcr.io.mirror

K8S_GCR_ENABLE=false
K8S_GCR_MIRROR=k8s.gcr.io.mirror

K8S_REG_ENABLE=false
K8S_REG_MIRROR=registry.k8s.io.mirror
```

## 自动更新

本仓库使用 Renovate 和 GitHub Actions 维护镜像与版本目录：

- `Renovate` 扫描 `apps/*/*/docker-compose.yml` 中的 Docker 镜像。
- AxonHub 使用 `pep440` 比较版本并持续跟踪预发布版本，兼容上游 `rc2`、`rc.5` 等编号格式，避免点号变化导致自动更新停滞；架构专用 tag 仍排除。
- `renovate-app-version.yml` 通过统一入口的 `sync` 命令处理本次提交改动的应用，同步 1Panel 版本目录和本 README 的编排表；浮动 tag 从上游 release 解析版本，等待 `validate` 成功后普通合并，并继续处理下一个串行更新。
- `Check App Updates` 在应用更新合入 `main` 后立即发送 Telegram 成功通知；每天还会核查 5 个应用的 GitHub latest release 与 registry digest，并持续发送 stale 或检查失败摘要。
- Telegram 通知需要同时配置 GitHub Secrets：`TELEGRAM_BOT_TOKEN` 和 `TELEGRAM_CHAT_ID`。任一 Secret 缺失、检查异常或通知发送失败都会让工作流明确失败。
- 配置完成后可手动运行 `Check App Updates`，勾选 `Send a Telegram test notification` 验证 Bot 和 Chat ID。
- `Validate App Store` 校验目录结构、compose 镜像、README 表格同步和脚本语法。

自动更新必须配置 `MERGE_ADMIN_TOKEN`，用于推送 Renovate 分支并按分支保护规则普通合并 PR；工作流使用自身的 `GITHUB_TOKEN` 显式触发下一轮 Renovate。可另外配置 `RENOVATE_TOKEN` 创建更新分支；只使用默认 `GITHUB_TOKEN` 推送 Renovate 分支时，GitHub 会抑制后续工作流触发。

## 创建本地应用

可参考 1Panel 官方文档：[如何提交自己想要的应用](https://github.com/1Panel-dev/appstore/wiki/%E5%A6%82%E4%BD%95%E6%8F%90%E4%BA%A4%E8%87%AA%E5%B7%B1%E6%83%B3%E8%A6%81%E7%9A%84%E5%BA%94%E7%94%A8)。

也可以参考 [1Panel App Store Skills](https://github.com/1Panel-dev/1Panel-appstore-skills)，其中包含 1Panel 本地应用包的打包规范、模板和校验步骤。

## 本地维护

使用 Python 3.10 或更新版本。首次运行校验或测试前安装依赖（同步和更新检查只使用标准库）：

```bash
python -m pip install PyYAML
```

日常只需要记住一个入口：

| 命令 | 用途 |
| --- | --- |
| `python scripts/appstore.py validate` | 离线、只读校验应用模板、版本目录及 README 表格 |
| `python scripts/appstore.py sync` | 根据 compose tag 同步版本目录及 README 表格 |
| `python scripts/appstore.py updates --allow-stale` | 联网检查上游 release 和镜像 digest，过期仅报告，检查失败仍返回错误 |

修改应用模板后，先运行 `sync`，再运行 `validate`。`sync --check` 可预览同步差异而不写文件；本地同步遇到 `latest` 时保留现有版本目录，Renovate 使用 `--resolve-latest` 查询上游版本。`updates` 默认只报告检查结果，通知参数由 GitHub Actions 使用。

修改维护逻辑后运行 `python -m unittest discover -s tests -p "test_*.py"`。完整选项可通过 `python scripts/appstore.py --help` 或各子命令的 `--help` 查看。

## 问题反馈

如发现本仓库模板配置错误或需要调整应用，请在 [本仓库 Issues](https://github.com/Elykia093/appstore/issues) 反馈。1Panel 本体问题请前往 [1Panel 主项目](https://github.com/1Panel-dev/1Panel/issues)。
