# emby-115-suite

Emby 播放 115 网盘视频，让播放器**直连 115 CDN**，视频流量不经过 NAS。

一个仓库装两件事：`emby_nginx` 负责判断请求该走哪条路，`emby_115` 负责把文件路径换成 115 直链。Compose 里顺带带上了**官方 Emby Server**，新装直接跑。

---

## 目录

- [解决什么问题](#解决什么问题)
- [工作原理](#工作原理)
- [功能特性](#功能特性)
- [快速开始](#快速开始)
- [环境变量](#环境变量)
- [验证是否走直链](#验证是否走直链)
- [常见问题](#常见问题)
- [已知限制](#已知限制)
- [维护与发布](#维护与发布)

---

## 解决什么问题

### 传统方式：流量全部经过 NAS

```
播放器 → Emby(NAS) → CloudDrive2 → 115 网盘
         ↑
    所有视频数据都从 NAS 上传带宽走
```

外网看片时速度受限于家庭上传带宽，NAS 性能不足时 4K 原盘基本没法看。

### 本项目：客户端直连 115 CDN

```
播放器 → Emby(NAS)  ──302──→ 115 CDN
         ↑                    ↑
    只传元数据            视频数据直连
```

NAS 只负责告诉播放器"去哪里取文件"，**视频数据完全不经过 NAS**。

---

## 工作原理

```
┌──────────┐   ①请求播放    ┌─────────────┐
│  播放器   │ ─────────────→ │ emby_nginx  │
└──────────┘                └──────┬──────┘
      ↑                            │ ②看有没有 MediaSourceId
      │                            │
      │                     ┌──────┴──────┐
      │                     ↓             ↓
      │              有（视频）      没有（页面/API）
      │                     ↓             ↓
      │              ┌───────────┐  ┌─────────────┐
      │              │ emby_115  │  │ emby_server │
      │              └─────┬─────┘  └─────────────┘
      │     ⑤ 302 Location  │ ③查文件真实路径
      └─────────────────────┘ ④向 115 换直链
                     │
                     ↓
              ┌─────────────┐
              │  115 CDN    │  ← 播放器直接从这里拉流
              └─────────────┘
```

**三个容器的分工：**

| 容器 | 作用 | 端口 |
|---|---|---|
| `emby_server` | Emby 本体，负责媒体库、元数据、播放会话 | `8096` |
| `emby_115` | 拦截播放请求，把文件路径换成 115 直链，返回 302 | 仅内网 `5115` |
| `emby_nginx` | 反向代理，按规则分流，对外暴露统一端口 | `8097` |

**分流规则用 `map` 指令完成，不用 `if`：**

```nginx
map $arg_MediaSourceId $emby_backend {
    ''      emby_server:8096;
    default emby_115:5115;
}
```

---

## 功能特性

### 多客户端 UA 隔离

115 的下载直链绑定生成时的 User-Agent，换一个 UA 请求会返回 `403 invalid signature`。

缓存 key 包含 UA：

```python
cache_key = md5(文件路径 + "|" + User-Agent)
```

`PotPlayer`、`Infuse`、`Emby Web`、手机客户端各自持有自己的直链，互不干扰。

### 令牌桶限流

115 对 API 调用有频率限制，短时间密集请求会触发风控。

内置令牌桶，默认每进程每秒 2 个请求：

```bash
RATE_LIMIT_RPS=2
```

所有 115 API 调用（目录查询、pick_code 查询、直链获取）都会先取令牌。

### 并发请求去重

拖动进度条时播放器会瞬间发出多个相同请求。同一缓存 key 只真正请求一次 115，其余请求等待复用结果。

### 可调缓存时长

```bash
URL_CACHE_TTL_MIN=15
```

115 直链有效期有限，缓存太久会拿到已失效的地址。

### 路径匹配保护

找不到 `pick_code` 时返回 `404` 而不是抛异常。

### nginx 侧的关键处理

| 参数 | 值 | 原因 |
|---|---|---|
| `proxy_buffering` | `off` | 302 要立刻返回，流式传输不占内存 |
| `proxy_read_timeout` | `3600s`（`location /`） | 长时间播放不断流 |
| `proxy_read_timeout` | `60s`（视频流 location） | 302 是瞬时响应，不需要长超时 |
| `User-Agent` 透传 | 是 | 网盘直链绑定 UA，改了会 403 |
| `Upgrade` / `Connection` | 透传 | Emby 实时通知依赖 WebSocket |
| `server_tokens` | `off` | 不暴露 nginx 版本 |

日志全部输出到容器标准流（`/dev/stdout`、`/dev/stderr`），不写容器内文件，由 Docker 日志驱动统一轮转。

---

## 快速开始

### 前置条件

- 一台装了 Docker 和 Docker Compose 的机器（NAS 或 Linux 都行）
- 115 账号 Cookie（需包含 `UID` / `CID` / `SEID` / `KID` 四项）
- 一个 **115 网盘里真实存在的目录**，并且已经挂载到能扫到的地方（见下面第 2 步）

### 目录结构

```
<你的目录>/
├── compose.yaml
├── 115.env
├── media/              ← 片库，挂给 Emby 扫描
│   └── 电影/
│       └── 阿凡达.strm
└── emby/
    └── config/         ← Emby 配置，首次启动自动生成
```

### 第 1 步：准备文件

把 [compose.yaml](compose.yaml) 和 [115.env.example](115.env.example) 放进同一个文件夹，然后把示例复制一份改名为 `115.env`。

`compose.yaml` 的内容就是这样，**Emby 本体已经在里面了，不用另外装**：

```yaml
services:
  emby_server:
    image: emby/embyserver:latest
    container_name: emby_server
    restart: unless-stopped
    ports:
      - "8096:8096"
    volumes:
      - "./emby/config:/config"
      - "./media:/media"
    environment:
      - TZ=Asia/Shanghai

  emby_115:
    image: sunuo/emby_115:latest
    container_name: emby_115
    restart: "on-failure:5"
    env_file: ./115.env
    depends_on:
      emby_server:
        condition: service_started
    environment:
      - TZ=Asia/Shanghai
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  emby_nginx:
    image: sunuo/emby_nginx:latest
    container_name: emby_nginx
    restart: "on-failure:5"
    ports:
      - "8097:80"
    depends_on:
      emby_115:
        condition: service_started
    environment:
      - TZ=Asia/Shanghai
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

> `emby_115` **不要**映射端口。它只在 Docker 内部网络被 `emby_nginx` 访问。
>
> 已经跑着 Emby 的人别直接用这份，看文末[已经有 Emby 了，怎么接](#已经有-emby-了怎么接)。

### 第 2 步：准备片库

Emby 要能"看见"片库，才能建媒体库。有两种方式：

**方式 A：STRM 文件（推荐，最省事）**

在 `media/` 下按自己的分类建文件夹，放入 `.strm` 文本文件。文件内容就是 115 里那个视频的路径，一行：

```
/CloudDrive2/115/电影/阿凡达.mkv
```

> STRM 只是一张"指路条"，本身不含视频。Emby 扫到它就知道有这么个片子，真正播放时由本项目的 302 网关去找 115 要地址。
>
> 本项目**不生成 STRM**，也不自动挂载 115。STRM 可以用 [qmediasync](https://github.com/sunuo310/qmediasync) 之类的工具生成，或者手动写。

**方式 B：真实挂载**

已经用 CloudDrive2 或 rclone 把 115 挂到本机了，那就把 compose 里的

```yaml
      - "./media:/media"
```

改成挂载点，例如：

```yaml
      - "/mnt/CloudDrive2/115:/media:rslave"
```

用真实挂载时，`MOUNT_PATH` 要按 **Emby 容器内看到的路径**（也就是 `/media/...`）来填，不是宿主机路径。

### 第 3 步：先启动 Emby，建好媒体库

```bash
docker compose up -d emby_server
```

浏览器打开 `http://<NAS_IP>:8096`，按向导建管理员账号，添加媒体库时选 **`/media`**（或它的子目录）。

建完之后，去 **设置 → 高级 → API 密钥 → 新建**，复制那串密钥，下一步要用。

### 第 4 步：填 `115.env`

```bash
# 客户端访问地址，填 NAS 的 IP 和 emby_nginx 的端口
PUBLIC_HOST=http://192.168.1.100:8097

# 上一步复制的 Emby API 密钥
EMBY_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# 115 登录凭证，四项缺一不可，英文分号分隔，不能换行
COOKIE=UID=1234567_A1_1234567890;CID=abcdef1234567890;SEID=abcdef1234567890abcdef1234567890;KID=abcdef1234567890abcdef1234567890

# 路径映射：{"Emby 里看到的路径前缀": "115 网盘路径"}
# 用 STRM 时填 STRM 内容里的前缀；用真实挂载时填容器内路径前缀
MOUNT_PATH={"/CloudDrive2/115": ""}

# 下列两项通常不用改
RATE_LIMIT_RPS=2
URL_CACHE_TTL_MIN=15
```

### 第 5 步：启动网关

```bash
docker compose up -d
```

### 第 6 步：连播放器

播放器的服务器地址填 **`http://<NAS_IP>:8097`**，用刚建的 Emby 账号登录。

> **8096 是 Emby 本体，8097 才是网关。** 日常看片连 8097，直连 8096 就绕过了 302，流量又从 NAS 走。

---

## 环境变量

### 必填

| 变量 | 说明 | 示例 |
|---|---|---|
| `PUBLIC_HOST` | 客户端访问地址 | `http://192.168.1.100:8097` |
| `EMBY_API_KEY` | Emby 的 API 密钥 | `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx` |
| `COOKIE` | 115 登录凭证（四项） | `UID=...;CID=...;SEID=...;KID=...` |
| `MOUNT_PATH` | Emby 路径 → 115 路径映射 | `{"/CloudDrive2/115": ""}` |

### 可选

| 变量 | 默认值 | 说明 |
|---|---|---|
| `RATE_LIMIT_RPS` | `2` | 每进程每秒 API 请求数 |
| `URL_CACHE_TTL_MIN` | `15` | 直链缓存时长（分钟） |

### MOUNT_PATH 详解

这是最容易配错的一项。

**格式**：`{"Emby 里看到的路径前缀": "对应的 115 网盘路径"}`

**示例 1**：CD2 把 115 根目录挂载到 `/CloudDrive2/115`

```bash
# Emby 里的文件路径：/CloudDrive2/115/电影/阿凡达.mkv
# 115 网盘里的真实路径：/电影/阿凡达.mkv
MOUNT_PATH={"/CloudDrive2/115": ""}
```

**示例 2**：CD2 把 115 的 `/媒体库` 目录挂载到 `/CloudDrive2/media`

```bash
# Emby 里的文件路径：/CloudDrive2/media/电影/阿凡达.mkv
# 115 网盘里的真实路径：/媒体库/电影/阿凡达.mkv
MOUNT_PATH={"/CloudDrive2/media": "/媒体库"}
```

**示例 3**：用真实挂载，Emby 容器内路径是 `/media`

```bash
# Emby 里的文件路径：/media/电影/阿凡达.mkv
# 115 网盘里的真实路径：/电影/阿凡达.mkv
MOUNT_PATH={"/media": ""}
```

**多个映射**：

```bash
MOUNT_PATH={"/CloudDrive2/115": "", "/CloudDrive2/quark": "/quark"}
```

**怎么确认配对了**：进 Emby 容器 `ls` 一下媒体库路径，看目录结构是否和 115 网盘一致。

```bash
docker exec emby_server ls /media
```

### COOKIE 获取

推荐用 115 Pad 端或微信小程序扫码获取，这类 Cookie 保活期较长。

必须包含四项：

```
UID=数字_字母_数字;CID=32位十六进制;SEID=64位十六进制;KID=32位十六进制
```

英文分号分隔，不能有换行。缺任意一项都会导致 115 API 返回鉴权失败。

---

## 验证是否走直链

播放一部影片，同时观察：

1. **NAS 网络流量** —— 几乎不增长说明走了直链
2. **浏览器 F12** → Network → 筛选 `stream` —— 应看到 `302` 状态码，`Location` 指向 `*.115cdn.net`

命令行验证：

```bash
# 带 MediaSourceId：应返回 302，Location 指向网盘 CDN
curl -s -o /dev/null -w "%{redirect_url}\n" \
  -A "你的播放器UA" \
  "http://<NAS_IP>:8097/emby/videos/<ID>/stream?api_key=<KEY>&MediaSourceId=mediasource_<ID>&Static=true"

# 不带 MediaSourceId：应返回 200，由 Emby 直接传流
curl -s -o /dev/null -w "%{http_code}\n" \
  "http://<NAS_IP>:8097/emby/videos/<ID>/stream?api_key=<KEY>"
```

拿到 302 的地址后，验证它真的能用：

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  -A "同一个UA" \
  -r 0-1023 "上一步返回的地址"
```

- `206` → 正常
- `403` → UA 不匹配或直链已过期

> `302` 只代表网关给出了地址，**不代表播放器已经播出画面**。如果 302 正常但还是黑屏，问题在播放器解码或 115 侧，见下面排查。

---

## 常见问题

### 播放时提示"没有兼容的流"或点开就停

按顺序排查：

1. **看日志有没有 `/emby/videos/` 请求**

   ```bash
   docker logs emby_115 --tail 50
   ```

   - **没有** → 302 没命中，检查 `MOUNT_PATH` 路径映射
   - **有，且返回 302** → 问题在 115 侧或播放器侧，继续第 2 步

2. **验证 302 是否正常**（命令见上一节）

   应返回一条 `https://cdnfhnfile.115cdn.net/...` 的地址。

3. **验证直链是否可用**（命令见上一节）

   `206` 正常，`403` 说明 UA 不匹配或直链过期。

### 502 Bad Gateway

上游没起来或容器名不对。

```bash
docker exec emby_nginx sh -c "getent hosts emby_server emby_115"
```

应该能解析出两个 IP。解析不到就是容器名或者网络不对。

### 有海报有简介，点播放却报错

九成是路径映射。先确认 Emby 里那个文件的实际路径：

```bash
docker exec emby_server ls "/media/电影"
```

再对照 `MOUNT_PATH` 的左边部分是否匹配这个前缀。

**用 STRM 的话要特别注意**：填的是 **STRM 文件内容里的路径前缀**，不是 STRM 文件本身所在的文件夹。

### 不同客户端交替播放时总有一个失败

缓存 key 不含 UA 会导致这个问题，当前版本已处理。如果用旧镜像请升级。

### 部分影片能播，部分不能

| 现象 | 原因 |
|---|---|
| 日志里**有** `/emby/videos/` 请求 | `MOUNT_PATH` 没映射对，或文件名有特殊字符 |
| 日志里**没有**请求但播不了 | 115 返回 403，见上面排查 |
| 提示"无兼容的流"且开启了转码 | 直链模式不要开转码，转码会走 NAS 中转 |

### Infuse 无法播放

Infuse 第一次请求（PlaybackInfo）和第二次播放（stream）的 UA 不同，115 校验不通过。

### WebSocket 连不上

Emby 的实时通知依赖 WebSocket，配置里已经处理。验证：

```bash
curl -i -N --max-time 5 \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  "http://<NAS_IP>:8097/embywebsocket?api_key=<KEY>"
```

应返回 `HTTP/1.1 101 Switching Protocols`。

### 改配置后不生效

```bash
docker compose up -d --force-recreate emby_115
```

`restart` 不会重新读取 `env_file`，必须 `--force-recreate`。

### 会不会被 115 封号

直链播放是 115 提供的正常功能，但高频 API 调用和多 IP 并发直链可能触发风控。

建议：

- 不要随意调高 `RATE_LIMIT_RPS`
- 不要多个服务共用同一个 115 账号的 Cookie
- 定期更新 Cookie

---

## 已知限制

| 限制 | 说明 |
|---|---|
| Infuse 不支持 | 两次请求 UA 不同，需要二次跳转机制 |
| 不支持转码 | 直链模式下开转码会走 NAS 中转，失去直链意义 |
| 限流是进程内的 | 多实例部署时各自计数，不是全局配额 |
| 仅支持 115 | 其他网盘需要改加密逻辑 |
| 不生成 STRM | 片库索引需要自己准备，见第 2 步 |
| 已有 Emby 需手动接入 | 见下节，不会自动接管旧配置 |

---

## 维护与发布

### 已经有 Emby 了，怎么接

Compose 里的 `emby_server` 只是给新装用户准备的。**已经跑着 Emby 的话，不要启动第二套，也不要用它覆盖旧配置。**

只需把两个网关服务加进你现有的 Compose，确保它们和 Emby 在同一个 Docker 网络，并且 Emby 在那个网络里的名字（或别名）是 `emby_server`：

```yaml
  emby_115:
    image: sunuo/emby_115:latest
    restart: "on-failure:5"
    env_file: ./115.env
    networks: [你的网络名]

  emby_nginx:
    image: sunuo/emby_nginx:latest
    restart: "on-failure:5"
    ports: ["8097:80"]
    networks: [你的网络名]
```

Emby 容器名不是 `emby_server` 的话，在它的网络配置里加个别名：

```yaml
    networks:
      你的网络名:
        aliases: [emby_server]
```

### 更新镜像

```bash
docker compose pull emby_115 emby_nginx
docker compose up -d --no-deps emby_115 emby_nginx
```

需要回滚时用更新前记录的镜像 digest，别指望 `latest`。

### 改代码

`115/` 和 `nginx/` 各自独立构建，改一边不用重建另一边。

```bash
docker build -t sunuo/emby_115:test ./115
docker build -t sunuo/emby_nginx:test ./nginx
```

### 发布到 Docker Hub

推送 `115/**` 或 `nginx/**` 的改动到 `main`，对应的 GitHub Actions 会自动构建；也可以在 Actions 页面手动运行。

需要在仓库 Secrets 里配置 `DOCKERHUB_USERNAME` 和 `DOCKERHUB_TOKEN`（推送权限）。

> 旧仓库 `emby_115` / `emby_nginx` 如果还留着自动发布，记得关掉，否则两边会互相覆盖同名 `latest` 标签。

---

## 致谢

- [`hicane/emby_115`](https://hub.docker.com/r/hicane/emby_115)
- [`sjtuross/emby115`](https://hub.docker.com/r/sjtuross/emby115)
- [Cane's Blog](https://hicane.com/archives/nas-gao-bie-alist-san-bu-shi-xian-emby-115-zhi-lian-bo-fang)

## 许可

使用前请确认你拥有相关网盘的合法访问权限。
