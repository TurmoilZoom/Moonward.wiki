# Moonward 的游戏资源下载

Moonward 安装、更新、修复和预下载原神、星穹铁道、绝区零、崩坏3 时，走 HoYoPlay 的 Sophon 分发。四个游戏在 `getGameConfigs` 里的默认方式都是 Chunk。更新和预下载并不看 `enable_ldiff`：本地版本出现在分支的 `diff_tags` 里，并且 `getPatchBuild` 返回了补丁清单，才用 ldiff；否则用新旧两份 Chunk 清单做块级复用。只有拿不到 Chunk 清单时，安装才退回压缩包。游戏文件下载固定使用 HTTP/1.1。

下文的版本号与分类数量取自 2026-11-03 对国服、国际服公开接口的读取。下载地址是否仍返回 403 或 404，没有再请求文件本体。

## 三种方式

| | Chunk | ldiff（Sophon Patch） | 压缩包 |
| --- | --- | --- | --- |
| 接口 | `getBuild`（GET） | `getPatchBuild`（POST） | `getGamePackages` |
| 差异从哪来 | 客户端比对目标版本和本地版本两份完整清单 | 服务端按 `diff_tags` 里的旧版本预先算好 | 服务端给出的完整包或按旧版本给出的增量包 |
| 复用粒度 | 整块。解压后 MD5 和大小都相同才复用 | 字节级。切片用 [HDiffPatch](https://github.com/sisong/HDiffPatch) 的 `HPatch.PatchZstandard` 打到旧文件上 | 整包或包内文件；增量包里可以再带 `.hdiff` |
| 能从哪些旧版本升级 | 旧版本的清单还取得到即可，不要求相邻版本 | 只有 `diff_tags` 里列出的版本。2026-11-03 原神、星穹铁道、绝区零分别列出 2、1、2 个 | 只有 `patches` 里列出的版本；没有对应增量包时下完整包 |
| 落盘 | 预下载把压缩块放在 `chunk/`；安装和更新直接拼进 `<文件>_tmp` | 补丁切片放在 `ldiff/` | 先写成 `<文件>_tmp`，校验后改名，再解压 |
| 新版本删掉的文件 | 旧清单有、新清单没有的路径，在全部文件写完后删除 | 补丁清单里该本地版本的删除列表 | 解压后的 `deletefiles.txt` |

`enable_ldiff` 会随配置返回，但选择逻辑不读它。2026-11-03 绝区零国服和国际服的该字段都是 `false`，`diff_tags` 却是 `3.2.0`、`3.1.0`，`getPatchBuild` 返回了非空清单。本地若停在这两个版本，Moonward 会走 ldiff。崩坏3 的 `enable_ldiff` 为 `false`，`diff_tags` 为空，`getPatchBuild` 的 `build_id` 为空，因此始终是 Chunk。

## 怎么选择

`default_download_mode` 为 `DOWNLOAD_MODE_CHUNK` 或 `DOWNLOAD_MODE_LDIFF` 时进入 Sophon。星穹铁道在读到配置后会被再写成 Chunk，即使接口给出别的值。

1. 全新安装：取正式分支的当前 Chunk 清单。不和本地旧文件做块级比对。另一个区服若在同一 NTFS 卷上且开了硬链接，MD5 相同的文件可以直接链过来。
2. 更新：本地 `game_version` 在 `main.diff_tags` 里，就 POST `getPatchBuild`。清单可用则下载模式为 Patch，否则取正式分支的当前清单，并用 `tag=<本地版本>` 再取一份旧清单。
3. 预下载：对象换成 `pre_download` 分支，判断用的是该分支自己的 `diff_tags`。两种清单都没有时直接失败，不退回压缩包，避免把一次无法开始的预下载记成已完成。
4. 修复：优先 Chunk。有本地版本时同样取旧清单做块级复用。没有 Chunk 清单、但压缩包提供了 `res_list_url` 时，改为按单文件清单修复。
5. 压缩包：只在上面没有拿到 Chunk 清单时，作为安装或非 Sophon 游戏的更新、预下载路径。

首页按钮的顺序是：没有可执行文件或读不到本地版本，显示继续下载；`main.tag` 高于本地版本，显示更新，不再看预下载；否则 `pre_download.tag` 高于本地版本时显示预下载。预下载是否已完成，先看 `config.ini` 的 `predownload=<本地版本>,<预下载版本>,<语音>` 是否与当前组合一致。不一致时，只有本地版本仍在预下载分支的 `diff_tags` 里，才会按 `ldiff/` 里的文件数和字节数对照 `getPatchBuild`。纯 Chunk 的预下载（崩坏3，以及本地版本不在 `diff_tags` 里的情况）没有这套磁盘检查，完成与否只看 `predownload` 这一行。

新版本上线后，`main.tag` 变为新版本，`pre_download` 变为空。此时首页显示更新，更新会使用已经落在 `chunk/` 或 `ldiff/` 里的数据。

### 2026-11-03 的分支

国服与国际服这次读到的正式版 tag、`diff_tags` 和预下载 tag 相同。下表是国服。

| 游戏 | 正式版 | `diff_tags` | 预下载分支 | `enable_ldiff` |
| --- | --- | --- | --- | --- |
| 原神 | 7.1.0 | 7.0.0、6.7.0 | 7.2.0，其 `diff_tags` 为 7.1.0、7.0.0 | true |
| 星穹铁道 | 4.6.0 | 4.5.0 | 无 | true |
| 绝区零 | 3.3.0 | 3.2.0、3.1.0 | 无 | false |
| 崩坏3 | 9.1.0 | 空 | 无 | false |

同一天，压缩包接口仍列出更旧的包：崩坏3 完整包 8.4.0、无增量包；原神完整包 5.5.0，增量包 5.4.0 与 5.3.0；星穹铁道完整包 4.4.0，增量包 4.3.0；绝区零完整包 3.2.0，增量包 3.1.0 与 3.0.0，另有一份 `pre_download.major` 为 3.3.0。这些地址当时是否 404 或 403，本次没有复测（待核实）。

## 取清单

调用关系是：

```text
getGameConfigs
  default_download_mode 不是 CHUNK / LDIFF
    → getGamePackages
  是
    → getGameBranches
         本地版本在该分支的 diff_tags 里
           → POST getPatchBuild
         没有可用补丁
           → GET getBuild（目标版本，先不带 tag）
           → GET getBuild（旧版本，tag = 本地 game_version）   # 更新、预下载、修复
         → 下载清单文件（zstd 压缩的 protobuf）
         → 按清单下载块或 ldiff 切片
```

`getGameBranches` 和 `getGameConfigs` 的 `launcher_id` 来自启动器常量，不来自 `config.ini`。

| 启动器 | `launcher_id` |
| --- | --- |
| 国服官方 | `jGHBHlcOq1` |
| 国际服官方 | `VYTpXlbWo8` |
| 原神 B 服 | `umfgRO5gh5` |
| 星穹铁道 B 服 | `6P5gHMNyK3` |
| 绝区零 B 服 | `xV0f4r1GT0` |

崩坏3 在 Moonward 里没有 B 服条目。国服接口主机是 `hyp-api.mihoyo.com`，国际服是 `sg-hyp-api.hoyoverse.com`。Chunk 与补丁清单的主机分别是 `downloader-api.mihoyo.com` 和 `sg-downloader-api.hoyoverse.com`，路径为 `/downloader/sophon_chunk/api/getBuild` 与 `getPatchBuild`。

`getBuild` 的查询参数：

| 参数 | 来源 | 作用 |
| --- | --- | --- |
| `branch` | `main.branch` 或 `pre_download.branch` | `main` 或 `predownload` |
| `package_id`、`password` | 同一分支对象 | 公开接口返回的访问凭据，不是用户密码 |
| `tag` | 空字符串、本地版本，或分支自身的 tag | 空字符串表示取该分支正在发布的版本 |

Moonward 不传 `plat_app`。

`getBuild` 返回的是清单索引，不是文件列表。每个资源分类一份：清单 id、压缩前后大小、清单 MD5、清单 URL 前缀、块 URL 前缀、统计。清单文件地址是 `{清单前缀}/{清单 id}`，解开后是 protobuf，逐文件记录路径、大小、MD5，以及每块的 id、偏移、压缩前后大小和 MD5。块地址是 `{块前缀}/{块 id}`。清单和块都用 zstd 解压；块在内存中解压后写入目标文件，不把解压后的单块另存成文件。实现假定单块压缩大小不超过 4 MiB，缓冲池单个数组的上限是 16 MiB。

2026-11-03 崩坏3 国服 9.1.0 的两份分类：

| `matching_field` | 文件数 | 块数 | 压缩后 | 解压后 | 去重后块数 |
| --- | --- | --- | --- | --- | --- |
| `asb` | 807 | 29101 | 约 29.0 GiB | 约 31.8 GiB | 29080 |
| `game` | 267 | 1698 | 约 0.90 GiB | 约 1.53 GiB | 1684 |

`asb` 对应 `StreamingAssets/Asb` 下的 Unity AssetBundle。`game` 是可执行文件、引擎库和少量内置音视频。一个分类就是 `getBuild` 里的一份清单。

### `tag`

取目标版本时先不带 `tag`。返回的清单没有 `build_id` 或没有清单文件，并且分支自己有版本号时，再用分支的 `tag` 请求一次。返回 `-202` 或仍然是空清单，则当作没有这份清单，不把异常抛到界面上。

2026-11-03 原神处于 7.2.0 预下载窗口，在预下载分支上复核：

- 不带 `tag`：返回 `tag=7.2.0` 的清单。
- `tag=7.2.0`：`retcode=-202`。

正式分支上，不带 `tag` 和带上该分支自己的版本号，结果相同。原神 `7.1.0`、崩坏3 `9.1.0` 都是如此。原神 `6.6.0` 仍能取到；崩坏3 `8.0` 返回 `-202`。本地版本取不到旧清单时，更新和预下载不再做块级复用。预下载对话框改为按整份清单的压缩体积统计，并显示「无可用补丁包，建议把游戏更新到最新版本后再开始预下载。」

窗口结束后，预下载分支不带 `tag` 会返回空清单、必须改带分支自身 tag 的行为，写在实现里，依据是上游 issue 1484、1563、1898 的用户日志。这次预下载窗口仍开着，没有在已经结束的分支上复验（待核实）。其他游戏「哪些旧版本还能取到」的完整边界，这次只复核了上面四个 tag（待核实）。

## Chunk 怎么落地

更新、预下载和修复在准备文件时：

1. 整文件 MD5 已与新清单一致、任务已标记完成，或可以从另一区服硬链接：只记进度。
2. 同路径旧文件里，解压后 MD5 和大小都相同的块，记为从旧文件该偏移拷贝。旧文件长度必须等于旧清单记录的大小；文件被截断或换了长度时，整份都不作为复用来源。
3. 同路径对不上时，再从「新版本已经移除的旧文件」里按解压后 MD5 找。崩坏3 的 asb 内容一变就换文件名，同路径会落空，块却多半还在即将删除的旧文件里。只从这些待删除文件复用，是因为它们要等全部文件写完才删，更新途中不会被换掉。
4. 预下载缓存 `chunk/<块 id>` 的长度等于压缩大小时，先当作本地块；真正写入时再校验压缩块 MD5，通过后在内存里解压。
5. 其余块从 CDN 下载。

写入始终按块偏移顺序追加到 `<文件>_tmp`。文件长度就是已写入位置，暂停后从该长度继续，不需要另记「哪些块已完成」。全部写完并校验整文件 MD5 后，用 `_tmp` 替换正式文件。旧文件在替换前只被读取。校验失败则删除 `_tmp`。替换之后，仍指向旧数据的其他区服硬链接会改到新文件。

网络侧同时最多 16 个块请求，全局最多 32 个已下载但还没写入的块，单个文件最多预读 16 块。预读名额用非阻塞占用：一个文件拿不到名额就等写到那一块再下，避免所有文件都握着预读块却没人释放名额。缓冲池随这次任务释放。单个文件失败后由重试策略最多再试 5 次。30 秒没有新数据视为停滞并交给这次重试；`HttpClient.Timeout` 只管到响应头，不管读到一半停住。

预下载不把块解压进游戏文件，只把还不能从本地复用的压缩块存进 `chunk/`。因此它不是无条件的全量下载：旧清单取得到时，只下变化的块。旧清单取不到时，才每个块都下。任务结束后删除整个 `chunk/` 和 `ldiff/`。这个目录与官方启动器共用；删的是整个目录，不是只删本次任务的块。

## ldiff

补丁清单没有 `tag` 参数。切片按清单里的偏移和长度从 `ldiff/<id>` 中截出，对旧文件调用 `HPatch.PatchZstandard`，结果写入 `_tmp`，按大小和 MD5 校验后才替换。没有旧文件的新增项，在标记了压缩时用空源打补丁，否则直接拷贝切片。同一个旧文件可能被多个新文件引用，所以旧文件要等全部合并结束后再删；新版本的路径不会被当作废弃原文件删掉。

合并失败的文件改为按目标版本的 Chunk 清单整文件重下，不再为了这几个文件去取旧清单做块复用。若此时正式版 tag 已经变了，或清单里找不到该文件，任务失败；已通过校验的文件保持已替换状态，本地版本号尚未改写，可以再修复。

## 并发、磁盘和 HTTP

游戏文件使用名为 `GameDownload` 的客户端，请求版本固定为 HTTP/1.1，并且不允许升到 HTTP/2。HTTP/2 会把并发请求复用到同一条 TCP 连接上。2026-10 在约 310 Mbps 的单线路上，一条 HTTP/2 连接大约只有 13 到 28 MiB/s，并且不稳定；HTTP/1.1 让每个并发请求各占一条连接，能到大约 37 MiB/s。同一次计时的中位数：

| 场景 | HTTP/1.1（MiB/s） | HTTP/2（MiB/s） | 中位数 |
| --- | --- | --- | --- |
| 块下载，16 路 | 30.2、31.4、27.8、33.7 | 22.8、23.2、28.1、22.1 | 30.8 对 23.0 |
| 整文件或预下载，16 路 | 34.1、27.3、35.5、36.8 | 23.6、22.3、22.4、24.1 | 34.8 对 23.0 |
| ldiff，3 路 | 28.8、30.0、25.4 | 24.7、13.6、17.4 | 28.8 对 17.4 |
| 只下到内存 | 35.2、38.2 | 13.1、13.6 | 36.7 对 13.3 |

连接在池里复用，下完一个块或文件后继续下一个，不是每块新建连接。RPC 的 `SocketsHttpHandler` 把 `PooledConnectionLifetime` 设为 5 分钟：连接从建立起最多在池中保留这么久，正在传数据时不会被拆掉，空出来之后不再借出。空闲超时没有单独设置。.NET 6 及以后（本仓库为 .NET 10）的默认空闲时间是 1 分钟。寿命到期后，交接期间可能短暂多出几条空闲连接；同时传数据的请求数仍由下面的信号量限制。

| 阶段 | 固态 | 非固态 |
| --- | --- | --- |
| Chunk 下载请求 | 16 | 16 |
| 预下载、ldiff 的同时下载文件数 | ldiff 为 3；Chunk 预下载仍是 16 个块 | ldiff 为 2 |
| 修复、Chunk 更新、硬链接安装、ldiff 合并时同时处理的文件数 | CPU 逻辑核数，最多 16 | Chunk 与硬链接安装为 2；非 Chunk 修复为 1；ldiff 合并为 2 |
| 全新安装且没有硬链接 | 同时处理的文件数等于 CPU 核数，下载请求仍不超过 16 | 同左 |

固态判定使用 `IOCTL_STORAGE_QUERY_PROPERTY` 的 `StorageDeviceSeekPenaltyProperty`：`IncursSeekPenalty == 0` 视为固态。2026-10 的磁盘计时是这些上限的依据：NVMe 上校验 12 到 16 路最快，大约 3.2 GiB/s，24 到 32 路反而更慢；机械硬盘上 6 路边读边写比 1 路慢约 40%，Chunk 仍留 2 路，让小文件处理时也有块在下载。ldiff 单路在那条 310 Mbps 线路上已经能占满带宽，文件又大，所以下载并发沿用当时官方按磁盘类型下发的 2 和 3，而不是 16。

官方启动器的并发、重试和超时来自 `getParamsConfig`。Moonward 不调用该接口，上面的数字是按 2026-09 到 2026-10 观察到的下发值，加上这次计时后写死的。

## 修复

游戏本体和原神的 WPF 包（千星沙箱）分开修。

Chunk 修复与更新使用同一套块复用：完好文件整份跳过；同路径或待删除旧文件里 MD5 相符的块本地拷贝；只下载坏块或缺失块。本地版本落后时，修复结束后删除新清单已经移除的路径。版本一致时这份删除列表为空。从不在旧清单也不在新清单里的多余文件，修复不会删除。

非 Chunk 的单文件修复按 `pkg_version` 逐文件核对大小和 MD5。

WPF 包只存在于原神。`config.ini` 的 `wpf_version` 与接口版本一致时，按 `beyond_pkg_version`（或配置里的清单路径）逐文件核对大小和 MD5；发现第一个损坏或缺失就停止扫描，然后重新下载并解压整个包。版本不一致时直接重下。清单不存在也视为未通过。

下表右侧是同一次对照里官方启动器的做法，整理时没有复测（待核实）。

| 情况 | Moonward | 官方启动器（待核实） |
| --- | --- | --- |
| 大小不变，多块文件里只坏一块 | 只下损坏的块，其余从原文件拷贝 | 该文件的块全部重下 |
| 文件被删除 | 下载缺失的块 | 下载缺失的块 |
| 文件被截断 | 长度对不上，不从该文件复用块 | 全部重下 |
| 清单外的多余文件 | 不删 | 不删 |
| 沙箱内容被改、大小不变 | 版本号相同仍会按文件清单校验，损坏则整包重下 | 按内容发现损坏后整包重下 |

## `config.ini`

本地要不要更新，只看游戏目录根下 `config.ini` 的 `game_version`。不读可执行文件的版本资源，也不读注册表。`getGameScanInfo` 只在游戏包体页用来对照主程序 MD5 和这一行是否一致，例如文件被手动覆盖过；它不参与更新判断。崩坏3 的该接口没有条目，这一项不显示。

Moonward 写入或更新这些键，并保留文件里原有的其他键（包括官方启动器写的 `uapc`、`downloading_mode`）：

| 键 | 写入值 |
| --- | --- |
| `game_version` | 安装、更新、修复写目标版本；预下载保持本地版本 |
| `game_biz` | 如 `hk4e_cn`、`bh3_cn` |
| `channel` / `sub_channel` | 国服 1/1，国际服 1/0，B 服 14/0 |
| `cps` | 国服和 B 服 `hyp_mihoyo`，国际服 `hyp_hoyoverse` |
| `sdk_version` | 已安装的渠道 SDK 版本；没有则为空 |
| `wpf_version` | 仅在这次任务带有 WPF 包时写入 |
| `predownload` | 仅 Moonward 写入，格式 `本地版本,预下载版本,语音`。更新开始后清掉。官方启动器原样保留 |

`channel` 与 `sub_channel` 同时被渠道 SDK 请求使用。游戏进程是否读取这两个键来决定登录渠道，没有在本机验证（待核实）。`uapc` 和 `downloading_mode` 的具体取值没有在协议里使用，含义未确认（待核实）。

另外两处同名文件不要和游戏版本混淆：渠道 SDK 是否重下还看 `sdk_version`，原神 WPF 是否重下还看 `wpf_version`。抽卡模块读的是旧版官方启动器目录中的 `config.ini`，字段是 `game_install_path`，用来定位游戏目录。

## 区服、硬链接和同时只跑一个任务

原神、星穹铁道、绝区零各有国服、B 服、国际服三条安装记录，路径、任务和设置分开存。默认安装目录用 `GameBiz` 做子目录，例如 `hk4e_cn` 与 `hk4e_bilibili` 不会落在同一个文件夹。B 服使用上表中单独的 `launcher_id`。渠道 SDK 在官服（channel 1 / sub_channel 1）为空；B 服请求带 channel 14、sub_channel 0，返回的压缩包在版本或自带文件清单不一致时用 7z 解进游戏目录，然后删除压缩包。

硬链接要求：设置了另一个安装目录、两个目录不是同一个路径、位于同一卷，且文件系统是 NTFS。满足时，MD5 相同的文件用硬链接代替下载。写入仍先落在 `_tmp`，校验通过才替换，所以更新一侧不会直接改写另一侧已经打开的正式文件。

国服和 B 服的可执行文件名相同，注册表键也相同：原神是 `HKEY_CURRENT_USER\Software\miHoYo\原神`，星穹铁道和绝区零各自同理。游戏设置页因此改的是同一组键，分辨率等设置两边共用。日志目录由同一组厂商名和产品名生成，卸载时如果另一个区服仍安装在不同目录，就保留这些日志和崩溃目录。

运行状态按进程路径区分区服：能确认进程位于另一个区服的安装目录时，本页不显示为运行中。启动前则只要同名可执行文件已在当前会话运行就拒绝，避免两个区服同时开着。取不到进程路径时，仍把该进程算作当前区服。

RPC 进程同时只执行一个安装任务。已有任务在跑时，新开始的任务进入排队，前一个结束后按创建顺序继续。

## 绝区零的基础资源

`scenarios_filter` 的 1 是完整资源（`CATEGORY_SCENARIO_FULL`），2 是基础资源（`CATEGORY_SCENARIO_BASE`）。2026-11-03 绝区零国服：

| 参数 | 分类数 | 其中 scenarios 含基础资源 | 只含完整资源 |
| --- | --- | --- | --- |
| 不传，或只有 `=1` | 116 | 18 | 98 |
| 只有 `=2` | 22 | 22 | 0 |
| `=1` 且 `=2` | 120 | 22 | 98 |
| `=0` | 返回 `-1000` | | |
| `=3` | 返回 `-502` | | |

不带 `=2` 时会缺「只属于基础资源」的分类。Moonward 的 `getGameBranches` 固定同时带 1 和 2。2026-11-03 这四个游戏里，只有绝区零的 `enable_scenario_pkg` 为 true。本地记录在游戏配置给出的路径里，内容为 `{"packageType":"BASE"}` 或 `"FULL"`，与官方启动器共用。选了基础资源时，只属于完整资源、并且本地还没有对应文件的分类，安装、更新、修复和预下载都跳过，避免一次更新把基础资源补成完整资源。语音按已选语言另算。若本地是基础资源，而分支的 `enable_base_pkg_predownload` 为 false，预下载对话框不可用。崩坏3、原神、星穹铁道的分类没有基础资源场景，带不带这个参数都不产生基础包选项。

## 压缩包

压缩包下载到 `<文件>_tmp`，请求带 `Range: bytes=<已有长度>-`。响应带有 `Content-Range` 的起始位置就从该位置接着写；没有则从临时文件开头覆盖。下完校验整个文件的 MD5 再改名。

解压使用 7z，从压缩包开头执行，中间没有续传点。暂停会中断解压，下次在压缩包已校验通过的前提下重新解压。解压期间压缩包和解压结果同时占用磁盘。包内若有 `hdiffmap.json` 或 `hdifffiles.txt`，解压后再做 HDiff；`deletefiles.txt` 列出要删的旧文件。安装或更新结束时，`ClearDeprecatedFiles` 删除遗留的压缩包、`.hdiff`、`chunk/`、`ldiff/` 和 `staging/`。预下载不删这些正式安装后才清理的废弃文件配置（`getGameDeprecatedFileConfigs` 的删除发生在安装、更新、修复结束，不在预下载）。

## 不接入的官方能力

PCDN 不接入。官方启动器可通过 `getParamsConfig` 把流量分给 xyvod，对应独立的 `xyvodsdk.dll`。Moonward 不随包分发该 DLL，也不调用它。该 DLL 在本机打开 HTTP 代理、失败后 302 回 CDN 的说法来自对 DLL 字符串和抓包的阅读，本次未复测（待核实）。

`getGamePlugins` 不使用。`getParamsConfig` 和 `getABTest` 不使用，并发与超时见上文的常量表。

## 参考

- 模式选择与清单：`Starward.RPC/GameInstall/GamePackageService.cs`
- 块调度与并发上限：`Starward.RPC/GameInstall/ChunkDownloadScheduler.cs`、`GameInstallService.cs`
- 下载、拼接、ldiff 合并、压缩包解压：`Starward.RPC/GameInstall/GameInstallHelper.cs`
- HTTP/1.1 客户端：`Starward.RPC/Program.cs` 中的 `GameDownload`
- 预下载对话框与完成判断：`Features/GameInstall/PreDownloadDialog.xaml.cs`、`Features/GameInstall/GamePackageService.cs`
- 分支与 `scenarios_filter`：`Starward.Core/HoYoPlay/HoYoPlayClient.cs`、`GameScenarioPackage.cs`
- 连接池空闲时间：[.NET 10 的 `PooledConnectionIdleTimeout`](https://learn.microsoft.com/dotnet/api/system.net.http.socketshttphandler.pooledconnectionidletimeout?view=net-10.0)，默认 1 分钟
- ldiff 使用的差分库：[HDiffPatch](https://github.com/sisong/HDiffPatch)
