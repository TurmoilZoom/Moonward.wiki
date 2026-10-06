# 静态资源管理流程

Moonward 的部分数据和图片（例如物品数据与物品图标）不随安装包分发。它们放在独立的资源仓库里，由 GitHub Actions 定期生成，同时发布到两个静态站点；客户端运行时再联网获取。

这样做有三个好处：出了新物品不用发新版本；资源站的流量和请求次数不占用应用更新渠道；一个站点不可用时，客户端可以自动换到另一个站点。

## 架构总览

```mermaid
flowchart LR
    subgraph SRC[上游来源]
        M[物品元数据]
        I[图片来源站点]
    end
    subgraph GH[GitHub]
        W[GitHub Actions<br>生成脚本]
        R[(Moonward-Assets<br>main 分支)]
        P[GitHub Pages<br>兜底]
    end
    CF[Cloudflare Pages<br>主源]
    APP[Moonward 客户端]

    M --> W
    I --> W
    W -- 有变化时由机器人提交 --> R
    W -- 发布 public/ --> P
    R -- 新提交触发自动部署 --> CF
    CF --> APP
    P -. 主源不可用时 .-> APP
```

| 组成 | 位置 | 作用 |
|---|---|---|
| 资源仓库 | [TurmoilZoom/Moonward-Assets](https://github.com/TurmoilZoom/Moonward-Assets)（公开） | 存放生成脚本、工作流和生成结果 |
| 生成脚本 | `scripts/` | 下载上游数据，补齐缺失的图片，统一缩放与压缩 |
| 工作流 | `.github/workflows/update.yml`（名称：「更新数据并发布」） | 定期运行生成脚本，提交变更并发布 |
| 主源 | Cloudflare Pages：`https://moonward-assets.pages.dev/` | 客户端优先请求 |
| 兜底 | GitHub Pages：`https://turmoilzoom.github.io/Moonward-Assets/` | 主源不可用时使用 |
| 客户端 | Moonward | 按顺序请求各站点，并在本地缓存数据和图片 |

两个站点内容相同，都只发布仓库里的 `public/` 目录，访问路径就是文件相对 `public/` 的路径。

## 资源仓库

### 目录约定

```
public/                 发布目录（两个站点都只发布这里）
  <游戏>/<资源>/         每类资源一个目录：数据文件 + 图片子目录
  _headers              Cloudflare Pages 的缓存规则
data/                   生成脚本的状态文件，不发布
scripts/                生成脚本，每类资源一个
  requirements.txt      Python 依赖（Pillow）
.github/workflows/      自动更新与发布
README.md               仓库说明
NOTICE.md               数据来源与第三方许可证
```

数据文件里引用的图片使用**相对数据文件所在目录的路径**。客户端从哪个站点拿到数据，就从同一站点拼出图片地址。

### 现有资源

| 路径 | 文件 | 生成脚本 | 状态文件 | 客户端使用方 |
|---|---|---|---|---|
| `genshin/beyond/` | `GenshinBeyondGachaInfo.json`（物品数组：`Id`、`Name`、`Rank`、`Icon`）<br>`icons/<资源名>.png` | `scripts/build_beyond.py` | `data/beyond-icons.json` | `GenshinBeyondGachaService` |

## 自动更新流程

### 触发时机

| 触发方式 | 说明 |
|---|---|
| 定时 | 每周一 03:00 UTC（北京时间 11:00） |
| 手动 | 在仓库的 Actions 页面选择「更新数据并发布」→ Run workflow |
| 推送 | 有人推送到 `main` 时，例如修改了脚本或工作流 |

同一时间只会运行一次工作流（`concurrency` 分组），不会出现两次运行同时提交或同时发布的情况。

### 运行步骤

1. **安装依赖**：pngquant 和 Pillow。
2. **生成资源**：运行生成脚本。
   - 下载上游元数据；**任意一份下载失败时脚本直接退出，本次运行失败，既不提交也不发布**，两个站点继续提供上一版内容。
   - 本次生成的条目数如果少于上一版的 90%，判定上游数据异常，同样中止。
   - 对数据里引用、但仓库里还没有的图片，按来源顺序依次下载（每个来源超时 30 秒，最多试 2 次）；下载后统一处理（见「图片处理」）。
   - 所有来源都下载不到的图片会列进本次运行的摘要；引用它的条目，图片字段留空。
   - 删除不再被任何条目引用的图片。
3. **提交变更**：`public/` 或 `data/` 有变化时，以 `github-actions[bot]` 身份提交 `chore: 更新资源` 并推送到 `main`。
4. **发布到 GitHub Pages**：上传 `public/` 并部署。
   - **定时运行且没有变化时跳过发布**。GitHub Pages 的 ETag 跟发布时间挂钩，内容没变只要重新发布一次 ETag 也会变，客户端就会重复下载。
   - 手动运行和推送触发时照常发布。
5. **Cloudflare Pages 自动部署**：Cloudflare 连接了本仓库，`main` 上的每个新提交都会触发部署，**包括机器人的提交**（2026-10-06 实测：机器人推送后约 17 秒部署完成）。

> 发布必须放在同一次工作流里完成。用工作流自带令牌推送的提交不会再触发其他工作流，所以不能依赖「机器人提交 → 触发另一个发布工作流」。

### 图片处理

- 统一转为 PNG；超过 256×256 的缩小到 256×256 以内。
- 在 CI 中用 pngquant 做有损压缩（`--quality=80-100`）；达不到画质下限、或压缩后反而更大时，保留无损原图。
- 每张图片的来源和是否已压缩记录在 `data/` 的清单里，格式为 `{"<图标名>": {"source": "...", "optimized": true}}`。已有的图片不会重复下载，已压缩的不会重复压缩。
- 本地运行时如果没有 pngquant，图片保持无损，`optimized` 记为 `false`；下次在 CI 中运行时会补做压缩。

### 当前数据来源

| 用途 | 来源 |
|---|---|
| 物品元数据（主要） | [Snap.Metadata](https://github.com/SnapHutaoRemasteringProject/Snap.Metadata)（Snap.Hutao.Remastered，MIT）的 `Genshin/CHS/BeyondItem.json` |
| 物品元数据（补全） | [AnimeGameData](https://gitlab.com/Dimbreath/animegamedata2) 的 `BydMaterialExcelConfigData`、`BeyondEmojiExcelConfigData` |
| 图片（按顺序尝试） | 1. Starward 静态资源站 → 2. Snap.Hutao.Remastered 静态资源站 → 3. [Nanoka](https://nanoka.cc/) |

素材版权归 miHoYo / HoYoverse 所有，许可证全文见仓库的 `NOTICE.md`。

## 发布与缓存

| | Cloudflare Pages（主源） | GitHub Pages（兜底） |
|---|---|---|
| 部署方式 | Git 集成：`main` 每个新提交自动部署 | 工作流的 deploy 任务（Pages 来源设为「GitHub Actions」） |
| 构建设置 | 框架预设 None；构建命令 `exit 0`；输出目录 `public`；生产分支 `main` | — |
| ETag | 按内容生成，内容不变就不变 | 跟发布时间挂钩，每次发布都会变 |
| 缓存头 | 图片 `max-age=2592000`（30 天，见 `public/_headers`）；其余文件 `max-age=0, must-revalidate` | 所有文件 `max-age=600`（10 分钟） |
| 不存在的文件 | 404 | 404 |

## 客户端如何使用

当前接入的代码：`Starward.Core` 的 `GenshinBeyondGachaClient.GetGenshinBeyondGachaInfoAsync`，以及 `Starward` 的 `GenshinBeyondGachaService`。

### 请求顺序

1. Cloudflare Pages（主源）
2. GitHub Pages（兜底）
3. 原上游数据源（数据较旧，只在前两个都不可用时使用）

- **每次都从主源开始**。即使上次回落到了兜底站点，主源恢复后也会自动切回来。
- 单个站点超时 15 秒，超时或出错就换下一个；全部失败时抛出异常，调用方记日志，下次触发时重试。
- 数据里的图片是相对路径，客户端用**实际返回数据的站点**拼出完整地址。所以图片和数据总是来自同一个站点；目前没有逐张图片的回退。

### 检查时机

| 时机 | 行为 |
|---|---|
| 本地还没有数据 | 立即获取 |
| 软件启动、打开对应页面、UIGF 导入 | 距上次检查满 1 天才联网检查 |
| 更新记录时出现本地未收录的新物品 | 立即检查（不受 1 天间隔限制） |

- **条件请求**：对上次成功的站点带 `If-None-Match`；服务器返回 304 时不写库。
- **防重复请求**：启动和打开页面同时触发时有锁保护，只会发出一次请求。
- **页面刷新**：数据有变化时页面会重新加载统计，新图标立即显示。

### 本地状态

| 设置项（`Setting` 表） | 含义 |
|---|---|
| `GenshinBeyondGachaInfoSource` | 上次成功获取数据的站点地址 |
| `GenshinBeyondGachaInfoETag` | 该站点返回的 ETag |
| `GenshinBeyondGachaInfoLastCheckTime` | 上次检查时间（含 304） |

图片由通用的 `FileCache` 按地址缓存在本地，有效期 90 天。

## 用量与限制

| 环节 | 官方限制 | 当前用量 |
|---|---|---|
| Cloudflare Pages 请求 | 静态文件请求免费且不限次数（只有调用 Functions 才计次） | 未使用 Functions，不计次 |
| GitHub Pages 流量 | 软限制 100 GB/月；另有未公开数值的限流，触发时返回 429 | 只在兜底时使用 |
| GitHub Actions | 公开仓库免费 | 每周 1 次，每次约 1–3 分钟 |
| GitHub Pages 发布 | 「每小时 10 次构建」的软限制不适用于自定义工作流发布 | 不受影响 |
| Cloudflare Pages 构建 | 每月 500 次 | 每次推送算 1 次，每月约几次到十几次 |

单个用户的请求量：数据每天最多检查一次，多数情况下只返回 304；每张图片只在第一次显示时下载一次。

**唯一需要留意的情况**：如果正好回落在 GitHub Pages 上，用户第一次打开页面时会一次性请求几百张图片，可能触发它的 429 限流。`FileCache` 会连续重试 3 次（中间不等待），失败的图片暂时显示为空，下次打开页面时重新请求。

## 日常维护

正常情况下**不需要任何操作**：上游有新数据时，每周的定时运行会自动更新并发布。

### 手动更新

在 Actions 页面运行「更新数据并发布」，或者执行：

```bash
gh workflow run update.yml --repo TurmoilZoom/Moonward-Assets
```

运行结束后，在这次运行的摘要（Summary）里查看条目数、图片数、本次下载与删除的数量，以及所有来源都缺失的图片清单。

### 某张图片所有来源都没有

1. 先等下一次运行，上游站点通常会陆续补上。
2. 急需时，手动补图：用 [AnimeStudio](https://github.com/Escartem/AnimeStudio) 从游戏客户端导出这张图，转成**不超过 256×256 的 PNG**（脚本只会缩放下载来的图片，不会处理手动放进来的），文件名就是数据里的图标名，放进对应资源的图片目录（例如 `public/genshin/beyond/icons/<图标名>.png`），然后推送到 `main`。
   - 工作流会保留已存在的图片，补上数据里的引用，并在清单里把来源记为 `unknown`、补做压缩。

### 修改脚本或工作流

直接推送到 `main`。推送会触发一次完整运行：生成、提交、发布到 GitHub Pages，Cloudflare 也会部署。

### 回滚

数据是每次运行重新生成的。单纯 `git revert` 数据提交没有用，下一次运行会重新生成同样的内容。数据有问题时，应该修改生成脚本（例如修正解析规则、调整来源），或者暂时停用工作流。

### 本地运行脚本

```bash
pip install -r scripts/requirements.txt
python scripts/build_beyond.py --out <输出目录> --state <状态目录>
```

不带参数时直接写入 `public/` 与 `data/`。建议本地验证时输出到临时目录，不要把本地生成的未压缩图片提交上去。

## 新增一类资源

**资源仓库**

1. 在 `scripts/` 新建生成脚本，输出到 `public/<游戏>/<资源>/`，状态文件写到 `data/`；数据里的图片用相对路径。
2. 在 `update.yml` 的「生成资源」步骤里调用这个脚本。
3. 需要长期缓存的图片目录，在 `public/_headers` 里加一条规则。
4. 在 `NOTICE.md` 补充数据来源与许可证。

**客户端**

1. 按相同的顺序请求：Cloudflare Pages → GitHub Pages（→ 原数据源，如果有）。
2. 用实际返回数据的站点拼出相对路径的完整地址。
3. 带 ETag 发条件请求，并限制检查频率，避免每次启动都全量下载。

## 排查

| 现象 | 检查 |
|---|---|
| 客户端图片不显示 | 看日志（`<数据目录>/data/log/Moonward_yyMMdd.log`）里的 `Beyond gacha info updated, source …` 或 `… not modified, source …`，确认用的是哪个站点；用浏览器打开对应图片地址看是否返回 200 |
| 工作流失败 | 打开这次运行的日志，常见原因是上游元数据下载失败，或条目数骤减触发了 90% 保护；失败时不会发布，站点保持上一版 |
| Cloudflare 没有更新 | 在 GitHub 的提交页面看「Cloudflare Pages」检查是否成功；也可以在 Cloudflare 控制台的部署记录里查看 |
| GitHub Pages 没有更新 | 定时运行且数据没变时会跳过发布，属于正常现象；手动运行会强制发布 |
