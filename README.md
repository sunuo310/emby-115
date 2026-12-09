# Emby 115 直连网关

一个仓库维护两个独立服务：nginx 接收播放器请求，emby_115 为匹配的视频请求生成 302 重定向。播放器从 115 读取视频，其他请求转发给 Emby。

## 接入已有 Emby

已有部署不必更换镜像名、端口或移动数据。新接入时，将两个网关服务与 Emby 放到同一 Docker 网络；Emby 必须可用名称 `emby_server:8096` 访问。示例使用外部网络，先把环境变量 EMBY_NETWORK 设为现有网络名（默认 media_default）。

1. 复制 `115.env.example` 为 `115.env`，替换地址、密钥、Cookie 和路径映射。
2. 执行 `docker compose up -d`，播放器连接宿主机的 8097 端口。
3. 修改 env 后执行 `docker compose up -d --force-recreate emby_115`。

## 参数

每行一个 KEY=value。Cookie 整行填写，不要提交真实配置。MOUNT_PATH 为 JSON 对象，例如 Emby 看到 /CloudDrive2/115/电影/A.mkv，网盘路径为 /电影/A.mkv，则将 /CloudDrive2/115 映射为空字符串。限流按进程计数，不是多个服务共享的账号限额。

## 发布

115/ 和 nginx/ 分别是两个镜像的构建目录。手动运行 GitHub Actions，或向 main 推送相应目录的变更即可发布；只改文档不发布。配置仓库 Secrets：DOCKERHUB_USERNAME 和 DOCKERHUB_TOKEN（推送权限）。切换发布来源后，避免旧仓库同时覆盖同名 latest 标签。
