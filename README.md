<h1 align="center">
  <img src="./assets/readme/readme-icon.svg" alt="JvedioNext" width="128" />
  <br>
  JvedioNext
</h1>

<p align="center">
  次世代离线影片管理工具，兼容 MDCX 已整理目录、标准番号库、非规则本地资源与 <code>.strm</code> 远程索引
  <br>
  提供 Windows 版与 Docker 版
</p>

<p align="center">
  <a href="https://github.com/spartawhy117/JvedioNext/releases/latest">最新版本下载</a>
  ·
  <a href="https://github.com/spartawhy117/JvedioNext/wiki">用户文档</a>
  ·
  <a href="./CHANGELOG.md">版本更新记录</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Docker-blue" alt="Platform: Windows / Docker" />
  <img src="https://img.shields.io/badge/frontend-NSH-1769AA" alt="前端：NSH" />
  <img src="https://img.shields.io/badge/backend-Rust-B7410E?logo=rust&amp;logoColor=white" alt="后端：Rust" />
  <a href="https://github.com/spartawhy117/JvedioNext/releases/latest"><img src="https://img.shields.io/github/v/release/spartawhy117/JvedioNext" alt="最新版本" /></a>
  <a href="https://github.com/spartawhy117/JvedioNext/releases"><img src="https://img.shields.io/github/downloads/spartawhy117/JvedioNext/total" alt="累计下载" /></a>
  <img src="https://img.shields.io/badge/License-GPL--3.0-blue" alt="License: GPL-3.0" />
</p>

<p align="center">当资源越来越多以后，JvedioNext 重点解决的是：怎么找、怎么补、怎么整理、怎么迁移</p>

<p align="center"><a href="./assets/readme/library.png"><img src="./assets/readme/library.png" alt="NSH 横版影片墙（示例数据）" width="100%" /></a></p>

## 它解决什么

- **找得到**：标准番号影片、MDCX 目录和本地资源分库管理，`.strm` 索引也能在标准影片库浏览
- **补得全**：按 VID / 演员 / Tag 搜远端，按本地状态决定是否补抓
- **筛得准**：按影片、演员与业务状态三类条件同时筛选，候选带结果数
- **迁得走**：通过用户数据包迁移媒体库、收藏和设置；原片与 FFmpeg 工具需单独保管
- **两端通用**：Windows 版与 Docker 版共用 NSH 前端和 Rust 后端，在桌面和浏览器里用同一套界面管理影片
- **更省内存**：相比旧版 .NET + React，Windows 版影片墙首屏和详情页的[内存占用降低 70% 以上](https://github.com/spartawhy117/JvedioNext/wiki/Memory-Usage)；Docker 版也适合在内存有限的 NAS 上常驻运行

## 怎么开始

> **从 13.9.0 或更早版本升级到 15.0.0**：
> - **Windows 版**：旧版自动升级不能跨代安装。先在旧版导出用户数据，把新版解压到空目录后再导入；导入不恢复本机目录授权，需在库管理中重新选择原目录。
> - **Docker 版**：仅 13.9.0 官方默认命名卷部署可保留原项目、卷名和挂载原地升级（先停写并冷备整卷）；其他旧版本（13.x 更早版本、12.1.x 及更早）或自定义数据布局仍需导出后导入新卷。
>
> 导入会覆盖目标数据；请保留旧版、原数据卷和原始备份。

**Windows 版**：下载 [最新版本](https://github.com/spartawhy117/JvedioNext/releases/latest) 便携包，解压后启动，选择「使用本机媒体库」或连接远程实例；导入本机库后如提示目录不可访问，请在媒体库管理中重新选择原目录。

**Docker 版**：按 [部署文档](https://github.com/spartawhy117/JvedioNext/wiki/Docker-Deployment) 配置目录映射，再运行 `docker compose up -d`，浏览器打开 `http://127.0.0.1:8080`。

## 主要能力

- **Amane 影片抓取**：标准影片库新增 Amane 支持，可单独使用，也可与 MetaTube 搭配。优先来源未命中时再查另一来源，已有资料只补缺项
- **版本识别**：中字 / 去码 / 版本后缀自动归组
- **本地影片库**：按目录生成合集，也可平铺整库或指定子目录，保留原有目录结构
- **远端搜索查漏**：搜 VID / 演员 / Tag，标出是否入库
- **库健康诊断**：在标准影片库内筛选待抓取影片、缺失资源和失效记录，补齐文件后可直接刷新
- **演员头像自动补全**：影片抓取时默认按 MetaTube → Amane → JavBus 查找缺失头像，已有头像不覆盖。右键刷新成功后才换图，失败时保留原图并说明原因
- **用户数据迁移**：导出导入覆盖库、资料、收藏与配置
- **批量扫描维护**：可在库管理一次扫描全部库，查看进度并停止
- **扫描统计**：标准库和混合库的索引文件数与影片数不同时，分列文件数、影片数和已抓取影片数
- **本机与远程**：Windows 版可直接管理本机库，也可连接部署在 NAS 上的 Docker 版

> 筛选工具栏、演员扩展信息、卡片角标、网页入库标记插件等细节见[使用指南](https://github.com/spartawhy117/JvedioNext/wiki/User-Guide)。

## 快速入口

- [使用指南](https://github.com/spartawhy117/JvedioNext/wiki/User-Guide)：库类型选择、建库扫描抓取、页面与设置速查、工作流、排障
- [Docker 部署](https://github.com/spartawhy117/JvedioNext/wiki/Docker-Deployment)：容器部署、访问控制、升级与数据迁移
- [支持的影片地址与路径](https://github.com/spartawhy117/JvedioNext/wiki/Media-Paths)：本地 / UNC / 映射盘 / `.strm` 五类来源与排障
- [标准库命名规则](https://github.com/spartawhy117/JvedioNext/wiki/Naming-Rules)：番号识别、版本后缀与分集规则
- [MDCX 兼容说明](https://github.com/spartawhy117/JvedioNext/wiki/MDCX-Compatibility)：MDCX 目录导入与只读边界
- [WebMarker 插件](https://github.com/spartawhy117/JvedioNext/wiki/WebMarker-Guide)：网页端已入库标记的安装与排障
- [Windows 版内存实测](https://github.com/spartawhy117/JvedioNext/wiki/Memory-Usage)：三个版本的内存占用、各场景降幅与测量方法

<a id="preview"></a>
## 预览

> 首图为横版影片墙，下方第一张为竖版。预览使用虚构的影片和演员资料，点击任意图片可查看 1920×1080 原图。

<p align="center"><a href="./assets/readme/library-portrait.png"><img src="./assets/readme/library-portrait.png" alt="竖版影片墙预览" width="24%" /></a> <a href="./assets/readme/library-management.png"><img src="./assets/readme/library-management.png" alt="库管理预览" width="24%" /></a> <a href="./assets/readme/search.png"><img src="./assets/readme/search.png" alt="搜索页：已入库与未入库影片对比" width="24%" /></a> <a href="./assets/readme/actors.png"><img src="./assets/readme/actors.png" alt="演员页预览" width="24%" /></a></p>
<p align="center"><a href="./assets/readme/tags.png"><img src="./assets/readme/tags.png" alt="标签页预览" width="24%" /></a> <a href="./assets/readme/favorites.png"><img src="./assets/readme/favorites.png" alt="收藏页预览" width="24%" /></a> <a href="./assets/readme/settings.png"><img src="./assets/readme/settings.png" alt="设置页预览" width="24%" /></a> <a href="./assets/readme/video-detail.png"><img src="./assets/readme/video-detail.png" alt="影片详情预览" width="24%" /></a></p>

<a id="environment"></a>
## 首次启动与可选工具

> Docker 版镜像已内置运行时与 FFmpeg，本节仅针对 **Windows 便携版**。

- [MetaTube 服务地址](https://metatube-community.github.io/)：使用 MetaTube 时填写自建或已有服务地址。仅用 Amane 抓取时，在「设置 → 抓取」启用 Amane 并填写地址和 Token，无需配置 MetaTube
- [FFmpeg](https://www.gyan.dev/ffmpeg/builds/)：生成预览和本地库封面时需要。在「设置 → 数据管理 → FFmpeg」可下载推荐版本；手动安装可通过「设置 → 诊断 → FFmpeg」打开工具目录。工具文件不随数据包迁移。

## 标准库命名规则

可识别标准番号、`FC2-PPV`、已确认的数字前缀素人番号与带厂商信号的无码番号；裸日期号无码不进抓取主链。

| 播放版本后缀 | 含义 | 分集 | 示例 |
| --- | --- | --- | --- |
| `-C` | 中文字幕 | 不支持 | `ABC-123-C` |
| `-CH` | 中文字幕 | 不支持 | `ABC-123-CH` |
| `-LTX` | 去码版本 | 不支持 | `ABC-123-LTX` |
| `-UC` | 其他版本 | 支持 | `ABC-123-UC_1` |

<a id="library-modes-quick"></a>
## 媒体库与目录源速览

| 媒体库类型 | 适合内容 | 元数据抓取 | 是否整理目录 | 是否删除原片 |
| --- | --- | --- | --- | --- |
| 标准影片库 | 规范番号影片、`.strm` 远程引用 | MetaTube / Amane（按抓取策略） | 会整理到标准库结构 | 扫描阶段不自动删除 |
| MDCX 只读资料库 | MDCX 抓取输出且含 NFO 或本地图片的影片 | 先读本地 NFO；可按需补空字段 | 不整理，不写入 | 不删除原目录和原文件 |
| 本地影片库 | 论坛或社区下载的国产、OF 等非标准 JAV 数据 | 不需要 | 按文件夹层级自动组织合集，不搬运 | 不删除原目录和原文件 |

### 支持的路径来源

| 路径形态 | 支持 | 说明 |
| --- | --- | --- |
| 本地磁盘目录 | 三种库均可 | 任意盘符，扫描目录自选 |
| UNC 网络共享 | 三种库均可 | `\\NAS\share\...` 形态，需当前会话可访问 |
| 映射网络盘 | 三种库均可 | 按可达性判定在线；断连时跳过该根并保留已有记录，恢复后可刷新 |
| `.strm` 远程引用 | 仅标准库 | 文件内写单行绝对 `http` / `https` 地址；不支持本地路径、网络共享、磁力链与多地址 |
| Docker 版授权根 | 仅 `/media` 下已授权目录 | 数据库卷不能放在网络共享上 |

写法与边界见 [支持的影片地址与路径](https://github.com/spartawhy117/JvedioNext/wiki/Media-Paths)、[MDCX 兼容说明](https://github.com/spartawhy117/JvedioNext/wiki/MDCX-Compatibility)。
<a id="library-modes-detail"></a>
<a id="core-overview"></a>
## 更多功能说明

筛选工具栏、演员页、标签页、收藏页、搜索页、库健康页与设置页的逐页操作说明见 [使用指南 · 页面速查](https://github.com/spartawhy117/JvedioNext/wiki/User-Guide)。

<a id="architecture-overview"></a>
## 架构概览

| 层 | 技术 | 说明 |
| --- | --- | --- |
| 前端 | NSH + TypeScript | Windows 版使用原生窗口，Docker 版通过浏览器访问，两者共用页面与组件。 |
| 本机与远程连接 | Rust | Windows 版本机库在应用进程内运行；连接远程实例时通过 HTTP 访问 Docker 版。 |
| 业务后端 | Rust | 两版共用媒体扫描、元数据抓取、播放会话、任务调度和数据迁移逻辑。 |
| 存储 | SQLite | `app_datas.sqlite` 存业务数据，`app_configs.sqlite` 存配置 |

<a id="acknowledgements"></a>
## 致谢

**能力实现**

- [metatube-sdk-go](https://github.com/metatube-community/metatube-sdk-go) — 元数据搜刮能力支持
- [clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) — Tauri 2 桌面应用架构与前端工程实践参考
- [jvedio](https://github.com/hitchao/jvedio) — 原版 jvedio 提供了离线影片管理的核心理念参考
- [MDCX](https://github.com/TypeJun/MDCX) — 外部管理媒体库的目录所有权划分与只读导入口径

**设计对照**

- [Jellyfin](https://github.com/jellyfin/jellyfin) — 播放能力协商的「上报 / 请求体内联 / 缓存兜底」三路、播放端形态与容器部署边界
- [JavBoss](https://github.com/Solr159/JavBoss) — 演员别名治理边界与筛选区设计
- [Stash](https://github.com/stashapp/stash) — 悬停预览分段策略与影片卡布局对照
- [SakuraMedia](https://github.com/tinypinglite/sakuramedia) — Docker 部署的目录边界、持久化与媒体挂载隔离
- [OpenAver](https://github.com/aoveR/OpenAver) — 搜索路径分流与来源前缀对照

<a id="disclaimer"></a>
## 特别声明

本软件（JvedioNext）**仅用于管理用户个人本地影片**，所有数据处理均在本地离线运行。

本软件**不提供任何非法内容分享功能**，不内置任何影片资源，不具备上传、分发或传播影片内容的能力。用户须自行确保所管理的内容符合所在地区的法律法规，开发者对用户的使用行为不承担任何法律责任。

<a id="support"></a>
## 赞助开发者喝奶茶

<details><summary>点击展开收款码</summary>

如果这个项目帮你省下了一些整理和排错时间，欢迎扫码支持开发者继续维护。

<p align="center"><img src="./assets/readme/wechatpay.png" alt="微信支付收款码" width="280" /></p>

</details>

---

<!-- repo-report:start -->
## 开发简报

> 自动更新：2026/11/29 17:47（Asia/Shanghai）

累计：版本发布数 77，已完成 Issue 95，未计划 Issue 0

当周（最近 7 天）：版本发布数 4，已完成 Issue 0，未计划 Issue 0
<!-- repo-report:end -->
