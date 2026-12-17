# doc/wiki 目录说明

本目录**只放要发布到 GitHub Wiki 的面向用户页面文档**。

判断标准只有一条：这份文档是否出现在 `scripts/publish-public-release.ps1` 脚本作用域的 `$wikiPageMap` 同步清单里。清单外的 Markdown 不属于本目录——即使用户可读，也应放到 `doc/research/`、`doc/modules/` 或 `doc/testing/`。

## 同步机制

`Sync-PublicWiki` 用脚本作用域的 `$wikiPageMap`（一份 `源文件名 → Wiki 页面名` 的显式映射），把本目录下的文档拷贝进 `spartawhy117/JvedioNext.wiki.git`：

| 源文件 | Wiki 页面 |
| --- | --- |
| `software-user-guide.md` | `User-Guide` |
| `webmarker-guide.md` | `WebMarker-Guide` |
| `docker-image-deployment.md` | `Docker-Deployment` |
| `standard-library-naming-rules.md` | `Naming-Rules` |
| `mdcx-compatibility-guide.md` | `MDCX-Compatibility` |
| `media-paths-guide.md` | `Media-Paths` |
| `memory-usage-comparison.md` | `Memory-Usage` |

同步时脚本会清空 Wiki 仓库（除 `.git`）后按清单重建，并生成 `Home.md`、`_Sidebar.md`、`_Footer.md` 三个导航页。因此：

- **不在清单里的文件不会被发布**，本 README 也不会上 Wiki。
- 不要在 Wiki 仓库手工改页面，下次同步会被覆盖；要改就改本目录的源文件。
- 清单里的文件缺失会让脚本直接抛错并中止发布。

## 新增一个 Wiki 页面要动的地方

三处必须一起改，否则要么页面不发布，要么导航点不到：

1. 在 `doc/wiki/` 下新建页面文档（正文面向用户，不写内部实现细节）。
2. 在脚本作用域的 `$wikiPageMap` 里加一条 `'<文件名>.md' = '<Page-Name>'`，页面名用连字符。
3. 在 `Get-WikiSidebarContent` 的侧边栏里补导航项，放在「上手 / 规则与兼容 / 版本」中合适的分组下；`Home.md` 的内容由 `Get-WikiHomeContent` 生成，`Assert-WikiSourceCoverage` 会校验每个映射页面都有入口。

删除页面则反向执行：删文件、删映射、删导航条目。`doc/README.md` 的 `### wiki` 分区同步增删。

**增删页面必须与 `$wikiPageMap` 改动落在同一提交**：只删文件不改映射，脚本 preflight 会因「映射了不存在的源文件」直接抛错中止发布；只改映射不删文件，旧页面会继续发布并与新页面并存。

## 侧边栏锚点自动校验

`$sidebarContent` 里的跨页链接写成 `[文字](Page#anchor)`。**改动正文标题时必须同步改锚点**，否则用户点到的是死链——历史上 Docker 部署文档重构后，8 个二级导航项坏了 6 个，一直没人发现。

为防止再次漂移，`Assert-WikiSidebarAnchors` 在 preflight 阶段做三件事：

1. 从 `Get-WikiSidebarContent` 取当前侧边栏，抽出所有 `Page#anchor`；
2. 用 `$wikiPageMap` 把页面名还原成 `doc/wiki/<文件名>.md`，按 GitHub 规则（`ConvertTo-WikiHeadingAnchor`：小写、去标点、空格转连字符、保留中文）算出该文档全部标题锚点；
3. 任一锚点对不上就 `throw`，中止发布并列出全部不匹配项。

因此**改标题后跑一次发布脚本就会立刻暴露问题**，不需要等用户点死链。`-SkipWikiSync` 会跳过该检查。

**侧边栏只跟到一级小节（`##`），不跟到三级（`###`）**：三级标题在历次重构中变动最频繁，且部分标题带标点（`compose.yaml`、`片源可写（rw）`、`down -v`），算出的锚点含双连字符等边角形态，容易与 GitHub 实际锚点产生偏差。

## 发布覆盖性校验

`Assert-WikiSourceCoverage` 与锚点校验一起挂在 preflight（`-SkipWikiSync` 可跳过），专门拦三类**静默失败**——不检查不会报错，只会让用户看到缺失或死链：

| 检查 | 不检查的后果 | 触发方式 |
| --- | --- | --- |
| `doc/wiki/*.md`（不含本 README）必须全部登记 `$wikiPageMap` | 加了文档却忘了登记，文件永远不进 Wiki，也不会报错 | 在 `doc/wiki/` 新建任意 `.md` |
| 每个映射页面必须在 `Get-WikiHomeContent` 里有入口 | 页面发了但 Home 里点不到，只能靠侧边栏或搜索 | 在 `$wikiPageMap` 加条目但没加 Home 链接 |
| 根 `README.md` 的 `/wiki/<Page>` 链接必须指向已登记页面 | public 仓 README 指向 404，用户点开是空的 | 在 README 引用未登记的 wiki 页面 |

三类覆盖性检查失败了都会列出全部问题项再中止，不是只报第一条。

## 写作约束

- 面向最终用户，只写「怎么用、怎么配、怎么排障」，产品内部链路、脚本名、数据库字段不进正文。
- 跨页引用在 Wiki 里的行为与仓库内不同：本目录文件被平铺拷贝，仓库内可用的 `standard-library-naming-rules.md` 这类相对链接在 Wiki 中并不指向 `Naming-Rules` 页面。跨页链接优先使用 Wiki 页面名（如 `Naming-Rules`）或完整 URL；仓库内导航链接只服务于本地阅读。
- 同理不要写 `https://github.com/<owner>/<repo>/blob/master/doc/wiki/<文件>.md`：它虽然能打开，但会把用户送到**仓库文件视图**而不是 Wiki 页面，样式与侧边栏全丢。跨页一律用 `https://github.com/<owner>/<repo>/wiki/<Page-Name>`。
- 正文里的图片、附件路径同样不会被脚本搬运，需要外链。
- 更新历史按 `doc/AGENTS.md` 收在文首「历史更新」小节，不散落大段增量记录。

## 与其它目录的分工

| 目录 | 承担什么 | 是否会进 Wiki |
| --- | --- | --- |
| `doc/wiki/` | 面向用户的 GitHub Wiki 页面 | 是，按 `$wikiPageMap` 清单 |
| `doc/research/` | 外部项目对照、概念科普、技术结论沉淀 | 否 |
| `doc/modules/` | 稳定职责域的正式设计合同 | 否 |
| `doc/testing/` | 测试类型、档位、覆盖与运行口径 | 否 |
| `docs/plan/`、`docs/checklist/` | 规划与施工稿 | 否 |
