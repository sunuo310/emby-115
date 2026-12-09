# Emby 115 直连网关

让支持 HTTP 重定向的播放器直接从 115 下载视频。**播放器连接网关，媒体库仍由原来的 Emby 管理。** 命中直链时，NAS 处理登录、媒体信息和播放地址，不中转视频字节。本项目不包含 Emby Server，不挂载网盘，也不生成 STRM。

## 两个服务怎么配合

| 容器 | 职责 | 端口 |
|---|---|---|
| emby_nginx | 播放器入口；转发 Emby 页面、API 和 WebSocket，保留 User-Agent 和 Range 请求头 | 宿主机 8097 → 容器 80 |
| emby_115 | 向 Emby 查询媒体源，将文件路径映射为网盘路径，查找文件并返回 302 Location | 容器内 5115，不需要对外开放 |

播放器请求视频的 `stream` 或 `original` 路径（可带扩展名）且带有非空 `MediaSourceId` 时，nginx 将请求交给 emby_115。媒体源和路径匹配后，播放器跟随 302 访问 CDN。其他普通请求转发到 `emby_server:8096`。直链按文件路径和 User-Agent 分开缓存，重复请求可复用结果；同时到达的同类请求会尝试合并。**直链是原文件，不是为设备转码后的版本。**

## 快速开始：接入已有的 Emby

以下命令在装有 Docker Compose 的 Linux 或 NAS 上执行。发布镜像的平台为 **linux/amd64**。已有同名服务的用户见下方「从旧部署迁移」，不要重复启动。

**1．确认 Emby 的容器网络。** 把下例的 `my-emby` 换成实际容器名：

```sh
docker inspect my-emby --format '{{range $name, $net := .NetworkSettings.Networks}}{{println $name $net.Aliases}}{{end}}'
```

选择一个用户自定义网络。网关需要在这个网络中通过 **emby_server** 这个服务名或网络别名访问 Emby 的容器端口 8096。如果 Emby 容器叫别的名字，在它的 Compose 网络配置中添加别名 `emby_server`。若没有合适的网络，可以新建并连接：

```sh
docker network create emby-gateway
docker network connect --alias emby_server emby-gateway my-emby
```

用 Compose 管理 Emby 时，也应把这个外部网络和别名写进 Emby 自己的 Compose 配置，以便重建后保留。

**2．准备文件。** 在包含本仓库 [compose.yaml](compose.yaml) 和 [115.env.example](115.env.example) 的目录内执行：

```sh
cp 115.env.example 115.env
chmod 600 115.env
```

编辑 `115.env`，按下一节填写。另在同目录的 **.env** 写一行 `EMBY_NETWORK=emby-gateway`，把值换成第一步选定的网络名。使用默认网络名 `media_default` 时可省略这行。两份 env 用途不同：**.env 给 Compose 选择网络，115.env 给网关提供运行参数**。

**3．启动网关。**

```sh
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
```

旧版 Compose 将命令中的 `docker compose` 换成 `docker-compose`。在播放器中把服务器地址设为 `http://你的服务器地址:8097`，仍用原 Emby 账号登录。直接连接 8096 会绕开网关。

## 115.env 怎么填

每行一个 `KEY=value`，注释放在单独一行。不要把真实 Cookie 或密钥提交到 Git，或贴进问题报告。

```dotenv
# 播放器访问网关的地址；不是 115 的地址
PUBLIC_HOST=http://nas.example:8097

# 在 Emby 管理后台的「API 密钥」中创建
EMBY_API_KEY=替换为自己的密钥

# 同一次 115 登录的四个字段；英文分号分隔，整行填写
COOKIE=UID=...;CID=...;SEID=...;KID=...

# 左侧是 Emby 容器看到的路径前缀，右侧是对应的 115 目录
MOUNT_PATH={"/CloudDrive2/115":""}

# 每个网关进程访问 115 的平均请求速率；建议保持 2，较保守可填 1
RATE_LIMIT_RPS=2

# 相同路径和 User-Agent 的直链缓存时长，单位为分钟
URL_CACHE_TTL_MIN=15
```

**判断路径是否填对：** 假设 Emby 报告的媒体源是 `/CloudDrive2/115/电影/A.mkv`，上例对应的网盘文件应是 `/电影/A.mkv`。如果 Emby 路径是 `/media/电影/A.mkv`，网盘文件却在 `/收藏/电影/A.mkv`，则填 `MOUNT_PATH={"/media":"/收藏"}`。使用 STRM 时看的是它指向的**媒体源路径**，不是存放 STRM 的文件夹。映射使用 JSON 双引号；多个前缀应避免重叠。

## 验证与排错

| 现象 | 先检查什么 |
|---|---|
| 8097 打不开或返回 502 | 两个网关容器是否运行；Emby 是否加入同一网络；网络别名和容器端口是否正确。 |
| 能浏览媒体库，但播放没走 302 | 确认播放器连接的是 8097；检查实际播放请求的路径及 MediaSourceId。转码请求与原文件直链是两种路径。 |
| 网关返回 400 或 404 | 对照 Emby 返回的媒体源 ID、路径前缀、网盘目录和文件名；检查 API 密钥与 Cookie。 |
| 已返回 302，播放器仍然报错 | 302 只证明网关给出了地址。检查播放器的实际错误、是否跟随跳转，以及到 CDN 时是否保留取链时的 User-Agent。若已收到数据，再查设备对视频、音轨和字幕的支持。 |
| 修改配置后没生效 | 修改 115.env 后执行 `docker compose up -d --no-deps --force-recreate emby_115`；单纯 restart 不会重读容器环境变量。 |

可用 `docker compose logs --tail=50 emby_nginx emby_115` 查看最近记录。浏览器可在开发者工具的「网络」中区分网关的 302 和 CDN 的 200/206。**日志可能带 api_key、会话标识，Location 可能含有效签名，分享前请遮盖。** 排查优先使用已有播放记录，不必批量请求直链。

## 更新、迁移与发布

- **已有部署：** 仓库合并不改变镜像名、端口或数据位置。已经使用 `sunuo/emby_nginx:latest` 和 `sunuo/emby_115:latest` 的用户可以继续使用原 Compose 和 env。若还挂载旧版 Python 或 nginx 配置，该挂载会覆盖镜像内文件；更新前先核对。
- **更新镜像：** 在实际部署目录运行 `docker compose pull emby_115 emby_nginx`，然后执行 `docker compose up -d --no-deps emby_115 emby_nginx`。需要回滚时，使用更新前记录的镜像 digest，而非可变的 latest。
- **维护源码：** [115](115/) 和 [nginx](nginx/) 分别构建，改一边不必重建另一边。修改完成后统一提交；只改本说明不会触发镜像构建。
- **发布到 Docker Hub：** 在仓库 Actions Secrets 中设置 `DOCKERHUB_USERNAME` 和具有推送权限的 `DOCKERHUB_TOKEN`。推送对应目录到 main，或在 Actions 页面手动运行相应工作流。每个服务只发布自己的 latest 标签。不要让旧仓库和新仓库同时发布同一标签。
