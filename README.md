# DailyTxT for TerraMaster TOS

TOS 应用仓库说明：DailyTxT 的容器化部署与应用中心打包准备。

## 应用简介

DailyTxT 是一个加密日记/日志 Web 应用，支持文件上传、Markdown、标签、搜索、多用户和导出。

- 上游项目：https://github.com/PhiTux/DailyTxT
- Docker 镜像：phitux/dailytxt:2.6.4
- 项目仓库：https://github.com/waskevin/tnas-app-dailytxt

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 2.6.4，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker run -d --name dailytxt --restart unless-stopped -e TZ=Asia/Shanghai phitux/dailytxt:2.6.4
```

官方 Docker Compose 使用容器端口 80、`SECRET_TOKEN`、管理员密码和 `/data` 持久化目录；本 TOS 包映射宿主端口 10044，并通过环境变量注入密钥和初始密码。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 DailyTxT 上游项目许可证为准。
- 本仓库仅包含 TerraMaster 应用说明与打包准备文件，不代表已提交 TerraMaster 审核。

## 相关链接

- 上游：https://github.com/PhiTux/DailyTxT
- 镜像：https://hub.docker.com/r/phitux/dailytxt


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。
