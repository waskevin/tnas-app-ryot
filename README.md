# ryot for TerraMaster TOS

ryot  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Ryot（Roll Your Own Tracker）是用于追踪媒体消费、健身和个人生活数据的自托管 Web 应用。

- 上游项目：https://github.com/ignisda/ryot
- Docker 镜像：ignisda/ryot:sha-ce5f2a9
- 项目仓库：https://github.com/waskevin/tnas-app-ryot

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 sha-ce5f2a9，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker compose up -d
```

Web UI 监听容器 8000 端口，TOS 映射到 10192。首次启动会执行 PostgreSQL 数据库迁移。

`SERVER_ADMIN_ACCESS_TOKEN` 仅用于管理接口，请在部署时替换示例值；不要把真实令牌提交到仓库。

## 配置与数据

- `DATABASE_URL` 连接 compose 内的 PostgreSQL 服务。
- PostgreSQL 数据持久化在 `postgres_storage` 卷（`/var/lib/postgresql/data`）。
- 配置项以[上游快速开始说明](https://github.com/IgnisDa/ryot#quick-start)为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：GPL-3.0（以 ryot 上游项目为准）。

## 相关链接

- 上游：https://github.com/ignisda/ryot
- 镜像：https://hub.docker.com/r/ignisda/ryot


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
