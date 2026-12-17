# Piik

[TNTcraftHIM/Piik](https://github.com/TNTcraftHIM/Piik) 的懒猫微服 LPK v2 打包。

自托管的「线上客厅」：Piik Server 跑一个频道，房间里可以共享屏幕、开语音、同步观影和
远程同乐，朋友用浏览器打开房间邀请链接即可加入。

## 运行方式

镜像 `ghcr.io/tntcrafthim/piik` 只包含 `/app/piik-server`（distroless，无 shell，以
65532 运行）。懒猫网关在 HTTP 层转发到容器的 8787 端口，WebSocket `/channel` 走同一
入口，所以 upstream 开了 `fix_websocket_header`。

| 环境变量 | 值 | 原因 |
|----------|----|------|
| `PIIK_WEB_ORIGIN` | `https://{{ .S.AppDomain }}` | 浏览器 Origin 校验必须与公开地址一致 |
| `PIIK_BIND_ADDRESS` | `0.0.0.0` | 网关从应用网络连进来 |
| `PIIK_DATA_DIR` | `/home/nonroot` | 镜像默认值，绑定到 `/lzcapp/var/piik` |
| `PIIK_OWNER_KEY` | `{{ .U.owner_key }}` | 首次启动建频道时的主人密钥，来自必填部署参数 |
| `PIIK_HOSTING_MODE` | `hosted` | 房间数据存服务器 SQLite，创建者离线房间也在线 |
| `PIIK_SERVICE_TRANSIT` | `off` | 默认 P2P；服务器 UDP 转发端口没有在懒猫侧暴露 |

`/tmp` 挂 tmpfs（房间备份、导入暂存用，见上游 Compose）。`run_as: "65532:65532"` 让
系统把 `/lzcapp/var` 按 65532 交给容器，因此不需要 `setup_script`。`run_as` 需要
lzcos 1.6.0+，所以 `min_os_version: 1.6.0`。

## 频道主人入口

上游用 `piik-server owner-link` 在容器内生成 `#owner=` 链接。微服里没有容器终端，
所以 `lzc-manifest.yml` 的 request inject 在 `/owner` 直接给出
`https://<域名>/#owner=<owner_key>`，点一下就能用当前浏览器成为频道主人。页面沿用
默认 `auth_required: true`，只有登录微服客户端的用户看得到。

## 入口

| 入口 | 路径 | 用途 |
|------|------|------|
| Piik | `/` | 房间界面，普通成员和访客都用这个地址和邀请链接 |
| 频道主人入口 | `/owner` | 显示主人链接，成为频道所有者 |

## 限制

- 只在懒猫客户端建立的网络内可达，公网朋友进不来，要公网需另做入口（frp/隧道等）。
- 画音默认浏览器之间 P2P（公共 STUN）。没有暴露服务器 UDP 8787，所以「使用服务器
  转发」不可用。
- 镜像是 distroless，不能用容器内命令做健康检查；就绪状态交给懒猫自动注入的上游
  TCP 探测（`piik:8787`）。

## 发布

`.github/workflows/lazycat.yml` 只在手动触发或每周二定时运行。`.github/lazycat-action.yml`
用 `delivery.mode: lazycat` 把 `ghcr.io/tntcrafthim/piik` 复制到懒猫镜像仓库并改写
manifest，同时发官方商店和喵喵商店（`community.lazycat.app.piik`）。

官方商店信息里的 PC 截图取自上游官网/文档（`docs/assets/guide/channel-room.zh-CN.png`、
`channel-source.zh-CN.png`），`support_mobile: false` 所以不需要移动端截图。

上游镜像 tag 带 `v` 前缀，另有 `-amd64` / `-arm64` 分架构 tag 和 `latest`，
`tag_regex` 只接受 `vX.Y.Z`。
