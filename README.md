# Emby 115 直连播放

用 Emby 管理片库，用播放器直接从 115 读取视频。**Compose 已附带[官方 Emby Server](https://hub.docker.com/r/emby/embyserver)、直链服务和 nginx，不用另装 Emby，也不用手动建网络。** 支持 linux/amd64。

## 第一次安装

**1. 准备片库和配置。** 把 [compose.yaml](compose.yaml) 和 [115.env.example](115.env.example) 放进同一个文件夹。把后者复制一份，命名为 `115.env`。在旁边新建 `media` 文件夹，放入已有的 STRM 片库。项目不会生成 STRM 或自动挂载 115。

例如，`media/电影/示例.strm` 里写的是 `/CloudDrive2/115/电影/示例.mkv`，对应的文件就应在 115 的 `/电影/示例.mkv`。如果使用真实挂载的媒体而非 STRM，把 Compose 中的 `./media` 换成宿主机的媒体目录，并按容器内的 `/media` 填路径映射。

**2. 启动 Emby，拿 API 密钥。** 在上述文件夹打开终端：
```sh
docker compose up -d emby_server
```
浏览器打开 **http://你的NAS地址:8096**，按向导创建管理员。添加媒体库时选择 **/media** 或它的子目录，然后到 Emby 管理后台的「API 密钥」新建并复制密钥。

**3. 填好 `115.env`，启动网关。** 每行一个设置，示例如下：
```dotenv
# 播放器访问的地址：把 nas.example 换成自己的 IP 或域名
PUBLIC_HOST=http://nas.example:8097
# 上一步复制的 Emby 密钥
EMBY_API_KEY=替换为自己的密钥
# 同一次 115 登录的四个字段，英文分号分隔，全部写在一行
COOKIE=UID=...;CID=...;SEID=...;KID=...
# 左边是媒体源路径前缀，右边是对应的网盘目录；空字符串表示网盘根目录
MOUNT_PATH={"/CloudDrive2/115":""}
# 下列两项通常不用改：每个进程的平均请求速率、直链缓存分钟数
RATE_LIMIT_RPS=2
URL_CACHE_TTL_MIN=15
```
```sh
docker compose up -d
```
现在把播放器的服务器地址填成 **http://你的NAS地址:8097**，用刚建的 Emby 账号登录即可。**8096 是 Emby 本体；日常直连播放用 8097。**

## 它怎么播放？

nginx 把普通页面和 API 请求交给 Emby。带有媒体源 ID 的视频播放请求交给直链服务：它按路径查找 115 文件，返回 302，让播放器去网盘读取原文件。不同 User-Agent 分开缓存直链，同一文件和 UA 的重复请求可以复用结果。播放器需要支持重定向，也需要能解码原文件。

## 常见问题

- **已经有 Emby？** 不要直接启动第二套或覆盖旧配置。保留原 Emby 配置、媒体挂载和端口；只需把两个网关服务加入同一 Compose 网络，确保 Emby 在该网络的名称或别名是 `emby_server`。新装示例使用独立配置卷，不会自动迁移旧片库。
- **有海报，点播放却找不到文件？** 检查四项 Cookie 是否来自同一次登录，再核对路径映射。STRM 库要填的是 **STRM 内容里的媒体路径前缀**，不是存放 STRM 的文件夹。
- **怎样确认走了直链？** 在浏览器开发者工具的「网络」里查看播放请求：网关返回 302，随后播放器从 CDN 读取视频。302 只代表已跳转，不代表已播出画面。分享日志时请遮住密钥、Cookie 和完整直链。
- **改了配置没生效？** 保存后执行 `docker compose up -d --force-recreate emby_115`。更新两个网关用 `docker compose pull emby_115 emby_nginx && docker compose up -d --no-deps emby_115 emby_nginx`。
