# migu_video

> 一个开箱即用的 IPTV 直播源管理系统镜像。内置咪咕源解析与第三方 M3U 订阅管理，带完整中文管理后台，专注直播源聚合、分组整理与稳定播放。

![总览](https://cdn.jsdelivr.net/gh/zhugehang888888-sudo/migu_video@main/docs/screenshots/02-dashboard.png)

## 仓库说明

> 本仓库**只提供 Docker 镜像**，不公开源码。镜像基于原 IPTV 项目深度定制，重新设计管理后台、修复播放与导入问题，并针对国产 NAS（飞牛 / 群晖等）做了导入加速优化。

- 镜像版本：`1688-v1.2.6`（后台版本 v1.2.6 · 修复源联动）
- 服务端口：`1688`
- 管理后台：`http://<你的IP>:1688/admin`
- 默认账号密码：`admin` / `admin123`（**登录后请立即修改**）

## 功能特性

- **会话登录**：后台采用 `/admin` 会话登录，地址栏不带密码；账号不预填、密码支持小眼睛显隐，登录态用 HttpOnly Cookie 保存，更安全。
- **总览面板**：服务状态、频道总数、分组数量、最近更新一目了然。
- **频道管理**：500+ 频道统一列表，支持在线播放、编辑、单频道隐藏/恢复。
- **节目分类**：按分组归类展示，支持分组置顶、排序、改名、整组隐藏，眼睛图标一键切换显示状态。
- **源管理**：咪咕内置源 + 自定义第三方源（M3U / M3U8 订阅地址或文件内容导入），支持编辑、解析、启停，源分组自动同步到频道与节目分类。添加/删除/禁用/启用第三方源只影响该源自身，咪咕源始终独立显示；禁用源即节目直接移除，启用即全部同步，删除源则相关节目彻底清除。
- **播放设置**：自定义播放页与回看、时移等参数。
- **EPG 管理**：节目单订阅与模糊识别。
- **数据备份**：配置一键导出 / 导入，修复了导入报错问题，方便迁移与恢复。
- **系统设置**：密码修改、服务参数调整，改密后可正常登录并查看节目明细。
- **咪咕解析**：游客模式友好提示；配置咪咕账号后稳定取流。
- **NAS 优化**：镜像重排为单层并把元数据前置，飞牛等 NAS 导入速度大幅提升（实测约 86 秒，原包约 172 秒）。

## 截图

| 后台登录 | 总览面板 |
| --- | --- |
| ![](https://cdn.jsdelivr.net/gh/zhugehang888888-sudo/migu_video@main/docs/screenshots/01-login.png) | ![](https://cdn.jsdelivr.net/gh/zhugehang888888-sudo/migu_video@main/docs/screenshots/02-dashboard.png) |

| 频道管理 | 节目分类 |
| --- | --- |
| ![](https://cdn.jsdelivr.net/gh/zhugehang888888-sudo/migu_video@main/docs/screenshots/09-channels-migu.png) | ![](https://cdn.jsdelivr.net/gh/zhugehang888888-sudo/migu_video@main/docs/screenshots/08-categories-migu.png) |

| 源管理 | 播放设置 |
| --- | --- |
| ![](https://cdn.jsdelivr.net/gh/zhugehang888888-sudo/migu_video@main/docs/screenshots/sources-clean-v2.png) | ![](https://cdn.jsdelivr.net/gh/zhugehang888888-sudo/migu_video@main/docs/screenshots/06-playback.png) |

| EPG 管理 |
| --- |
| ![](https://cdn.jsdelivr.net/gh/zhugehang888888-sudo/migu_video@main/docs/screenshots/07-epg.png) |

## 安装

两种镜像源任选其一，内容完全一致。已为两种源分别准备好 compose 文件，可直接下载使用：

- Docker Hub 源：[docker-compose.yml](docker-compose.yml)
- GHCR 源：[docker-compose-ghcr.yml](docker-compose-ghcr.yml)


### 方式一：Docker Compose（推荐）

新建 `docker-compose.yml`，按你选择的镜像源二选一。

**Docker Hub 源**：

```yaml
services:
  migu_video:
    image: xiaoyaozhikeji/migu_video:1688-v1.2.6
    container_name: migu_video
    restart: unless-stopped
    ports:
      - "1688:1688"
    environment:
      TZ: Asia/Shanghai
      mport: "1688"
      mpass: "admin123"
      mdataDir: /iptv/data
      mblank: "true"
      menableMigu: "true"
      menableBuiltInSources: "false"
      menableBuiltInSubscriptions: "false"
      mrateType: "2"
    volumes:
      - ./data:/iptv/data
```

**GHCR 源**：只需把上面 `image:` 一行改为：

```yaml
    image: ghcr.io/zhugehang888888-sudo/migu_video:1688-v1.2.6
```

其余配置完全相同。启动：

```bash
docker compose up -d
```

升级镜像时改 `image:` 的 tag，再执行 `docker compose pull && docker compose up -d`。数据都在 `./data`，升级不丢配置。

### 方式二：Docker 命令

```bash
# Docker Hub
docker pull xiaoyaozhikeji/migu_video:1688-v1.2.6
docker run -d --name migu_video -p 1688:1688 \
  -v ./data:/iptv/data \
  xiaoyaozhikeji/migu_video:1688-v1.2.6

# 或 GHCR
docker pull ghcr.io/zhugehang888888-sudo/migu_video:1688-v1.2.6
docker run -d --name migu_video -p 1688:1688 \
  -v ./data:/iptv/data \
  ghcr.io/zhugehang888888-sudo/migu_video:1688-v1.2.6
```

> 数据目录是 `/iptv/data`（不是 `/app/data`），账号、源、分组等配置都存这里，务必挂载。两个仓库均为公开，无需登录即可拉取。若在飞牛 / 群晖 NAS 上使用，直接在容器管理界面导入以上镜像，映射端口 `1688` 即可。

## 使用

容器启动后访问：

```
http://<你的IP>:1688/admin
```

输入默认账号 `admin`、密码 `admin123` 进入后台，建议第一时间在「系统设置」中修改密码。随后可在「源管理」添加 M3U 订阅源或配置咪咕账号，频道与分类会自动同步。

## 反馈

- 问题反馈：提交 [GitHub Issue](https://github.com/zhugehang888888-sudo/migu_video/issues)

## 打赏

> 如果这个项目帮到了你，可以扫码请作者喝杯咖啡，赞助完全自愿，不影响任何功能。

| 微信 | 支付宝 |
| --- | --- |
| ![微信赞助](https://cdn.jsdelivr.net/gh/zhugehang888888-sudo/juhaokan@main/docs/donate/wechat.jpg) | ![支付宝赞助](https://cdn.jsdelivr.net/gh/zhugehang888888-sudo/juhaokan@main/docs/donate/alipay.jpg) |

## 免责声明

> [!IMPORTANT]
> 1. 本仓库仅供学习使用，请尊重版权，请勿利用此仓库从事商业行为及非法用途！
> 2. 使用本仓库的过程中可能会产生版权数据。对于这些版权数据，本仓库不拥有它们的所有权。为了避免侵权，使用者必须在 24 小时内清除使用本仓库的过程中所产生的版权数据。
> 3. 由于使用本仓库产生的包括由于本协议或由于使用或无法使用本仓库而引起的任何性质的任何直接、间接、特殊、偶然或结果性损害（包括但不限于因商誉损失、停工、计算机故障或故障引起的损害赔偿，或任何及所有其他商业损害或损失）由使用者负责。
> 4. 禁止在违反当地法律法规的情况下使用本仓库。对于使用者在明知或不知当地法律法规不允许的情况下使用本仓库所造成的任何违法违规行为由使用者承担，本仓库不承担由此造成的任何直接、间接、特殊、偶然或结果性责任。
> 5. 如果官方平台觉得本仓库不妥，可联系本仓库更改或移除。

本项目仅供学习交流使用，不提供、不存储、不分发任何影视或直播内容。所有播放源均由使用者自行配置，与本仓库作者无关。请遵守当地法律法规，请勿用于任何商业或侵权用途。
