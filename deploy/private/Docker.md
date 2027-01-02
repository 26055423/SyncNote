# 同频私有版 · Docker 在线安装包

适用 Linux x86_64、ARM64 和支持 Docker Compose v2 的 NAS。安装目录需支持 POSIX 文件权限、UID 10001 和本地持久化。需要管理员权限、支持 `--wait` 的 Compose，及能拉取 GHCR、Docker Hub 的网络。ZIP 内含部署程序和示例配置，镜像在安装时下载。私有镜像需先使用有读取权限的账号登录 GHCR。

## 新安装

1. 将 ZIP 解压到长期保留的空目录，进入含有 `VERSION` 的目录。不要把新包覆盖到已有实例。
2. 以管理员身份运行 `sh install.sh`。脚本检查同名实例、下载指定版本、确认 Web 与网关的发布提交一致，再创建密钥和配置。拉取镜像失败时不会创建新的配置或数据目录。
3. 打开 [同频交易台](http://localhost:18886)，立即设置独立的访问密码。网关支持真实交易，首次体验请先使用模拟账户。
4. 默认只允许本机访问。NAS 用户可以通过 SSH 端口转发访问，例如 `ssh -L 18886:127.0.0.1:18886 用户名@NAS地址`。也可以在 NAS 配置可信 HTTPS 反向代理，按实际地址修改 `.env` 的 `PUBLIC_ORIGIN`（无尾斜线），设置 `COOKIE_SECURE=1` 后运行 `sh update.sh compose up -d --wait`。请保留外部 Host、Origin 和 WebSocket 升级头。

安装后保留整个目录，包括隐藏文件 `.env`、`data`、`config` 和 `update-state`。如果初始化后启动失败，运行 `sh update.sh compose ps`、`sh update.sh compose logs --tail 50` 检查状态。修正问题后使用 `TONGPIN_TAG=$(cat VERSION) sh update.sh compose up -d --wait` 重试首次启动。

## 升级和回退

在原安装目录中运行下方命令拉取最新正式版，也可指定版本，如 `TONGPIN_TAG=v1.2.3 sh update.sh fetch`。可定时执行下载命令，它不会重启服务。直接执行 `sh update.sh fetch` 会读取 .env 中的初装版本。

```sh
TONGPIN_TAG=stable sh update.sh fetch
```

确认本次下载成功后，阅读对应版本的更新说明，核对配置变化并备份数据。请先退出券商会话、确认没有未决指令和进行中的会议。下面的切换会重建 Web、代理及网关，健康检查失败会尝试恢复上一版。

```sh
sh update.sh apply --idle-confirmed
sh update.sh compose ps
```

手动回退使用 `sh update.sh rollback --idle-confirmed`，同样需先确认空闲和备份。回退镜像不撤销数据库变更。日常启停使用 `sh update.sh compose` 加相应子命令，保证沿用已切换的镜像。详见 [升级说明](update.md)。
