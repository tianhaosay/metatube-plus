# MetaTube 插件（metatube-plus 定制版）

> 本仓库是 [jellyfin-plugin-metatube](https://github.com/metatube-community/jellyfin-plugin-metatube) 的定制分支（基线 `f7c1f33`），
> 上游原始 README 快照见 [README.upstream.md](README.upstream.md)。
> 配合后端 [metatube-plus](https://github.com/tianhaosay/metatube-sdk-go) 使用。
>
> A customised build of the MetaTube plugin for Emby/Jellyfin, made to pair with the
> [metatube-plus](https://github.com/tianhaosay/metatube-sdk-go) backend.

## 先起后端（配套容器）

本插件要配一个后端才能工作。后端已发布为公开镜像，**不需要登录、不需要自己构建**：

```bash
docker pull tianhaosay/metatube-plus
```

或者直接用 compose 起（最小可跑配置，只够刮削中文化）：

```yaml
services:
  metatube:
    image: tianhaosay/metatube-plus
    container_name: metatube
    ports:
      - "8080:8080"
    restart: unless-stopped
    volumes:
      - ./mapping:/data/mapping
    environment:
      - MT_MAPPING_ACTOR_FILE=/data/mapping/mapping_actor.xml
      - MT_MAPPING_INFO_FILE=/data/mapping/mapping_info.xml
      - MT_GENRE_DICT=/data/mapping/genre_dict.json
```

- 不写标签即 `latest`，也就是**当前最新版**；
- 要控制台（库体检 / 批量修复 / 日志），另加 `MT_MANAGE`、`MT_MANAGE_EMBY_URL`、`MT_MANAGE_EMBY_API_KEY` 三个变量，完整说明见[后端 README 的部署一节](https://github.com/tianhaosay/metatube-sdk-go#部署)；
- 容器起来后，在本插件设置页把 `Server` 指向它，例如 `http://<host>:8080`。

## 配套关系

| 部件 | 仓库 | 负责什么 |
|---|---|---|
| 插件（本仓库） | `tianhaosay/metatube-plus` | 取数通道、标题/简介翻译、设置页、「无码破解」「中文字幕」类型整理 |
| 后端 | [`tianhaosay/metatube-sdk-go`](https://github.com/tianhaosay/metatube-sdk-go) | 演员/流派中文化、简介处理、库体检、批量修复、控制台 `/ui` |

后端 + 本定制插件是**推荐组合**：后端要读的 4 个运行开关直接出现在插件设置页里，改完约 15 秒生效，不用碰配置文件。
只装插件、装上游原版后端也能跑，但这 4 个开关得手工写进 `MetaTube.json`，且拿不到控制台、体检和批量修复。

## 本定制版改了什么

**设置页多出 4 项**（仅 Emby 构建显示，值写进同一份 `MetaTube.json`）：

| 设置项 | 字段 | 默认 | 谁在用 / 作用 |
|---|---|---|---|
| 隐藏作品简介 | `DisableSummary` | 关 | 后端：清空简介字段 |
| 启用演员兜底 (JavDB) | `EnableActorFallback` | 开 | 后端：主源没演员时向 JavDB 查一次，查不到记 12 小时 |
| FANZA 冷却间隔 | `FanzaRateLimit` | `0` | 后端：FANZA 两次请求的最小间隔 |
| JavDB 冷却间隔 | `JavdbRateLimit` | `10s` | 后端：JavDB 两次请求的最小间隔 |

**Organize Metadata 任务增强**（Emby → 计划任务）：

- 「无码破解」与「中文字幕」**在同一套逻辑、同一次遍历、同一次写回**中处理，两者天然一致，不设独立开关
  （中文字幕本身也没有开关，加开关反而会让两个类型脱节）；
- 按文件名（`-LTX` / `-U` / `-UC`）**对称增删**「无码破解」类型：加上后缀就加类型，改名去掉后缀就移除；
- 按文件名（`-C` / `-UC` / `ch` /「中文字幕」字样）或同目录外挂字幕文件判定「中文字幕」标签，有则加、无则删；
- 这两项只维护**类型/标签**，不会改动任何图片文件。

> **关于「中文字幕」角标**：这项保持上游原版，本定制版没有改动它，**默认关闭**（`EnableBadges=false`）。
> 原因是上游的角标做法会让 Emby 在扫描媒体库时把远程角标图下载并覆盖到影片海报上（本项目实测确认过，
> 会导致海报被永久烧上角标）。确实需要角标可以自行在插件设置页开启，但请知悉这一行为。

**两个默认值调整**（只影响新装或重置配置时的初始值）：

- `TranslationMode`：`Disabled` → `Both`（后端不再翻标题/简介，插件必须自己翻）
- `TranslationEngine`：`Baidu` → `GoogleFree`（免密钥即可用）

抓取、解析、命名、图片、数据库等逻辑与上游一致。

## 安装（Emby）

1. 从 [Releases](https://github.com/tianhaosay/metatube-plus/releases) 下载 `MetaTube.zip` 或 `MetaTube.dll`。
2. 放到 Emby 的插件目录：`<emby>/config/plugins/MetaTube.dll`。
3. 重启 Emby。
4. 打开 插件 → MetaTube：
   - `Server` 填后端地址，例如 `http://<host>:8080`
   - `Token` 后端未启用鉴权时留空
   - `TranslationMode` 必须非 `Disabled`（推荐 `Title` 或 `Both`）

## 构建

```bash
# Emby 4.x
dotnet build Jellyfin.Plugin.MetaTube/Jellyfin.Plugin.MetaTube.csproj -c Release.Emby

# Jellyfin 10.11.x
dotnet build Jellyfin.Plugin.MetaTube/Jellyfin.Plugin.MetaTube.csproj -c Release
```

产物在 `Jellyfin.Plugin.MetaTube/bin/Release.Emby/net8.0/`。

## 与上游同步

```bash
git fetch upstream
git merge upstream/main
```

定制部分集中在 `Jellyfin.Plugin.MetaTube/Configuration/PluginConfiguration.Plus.cs` 与
`Jellyfin.Plugin.MetaTube/ScheduledTasks/OrganizeMetadataTask.cs`，上游改动时冲突面较小；合并后记得重新编译并把 DLL 换到 Emby 再重启。

## 上游文档

安装、命名规则、数据源、自动翻译等通用说明仍以上游为准：

- [插件安装](https://metatube-community.github.io/wiki/plugin-installation/)
- [文件命名规则](https://metatube-community.github.io/wiki/naming-rules/)
- [自动翻译](https://metatube-community.github.io/wiki/auto-translation/)
- [数据源](https://metatube-community.github.io/wiki/metadata-providers/)
- [上游 Wiki](https://metatube-community.github.io/wiki/)

## 许可

沿用上游 [MIT](LICENSE) 许可。
