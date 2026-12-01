<div align="center">

# 🎵 Music Studio

**本地音乐智能刮削、乱码修复与曲库整理工具**

Windows 桌面安装版（开箱即用） · Docker / NAS 容器版（`amd64` / `arm64`）

[![Release](https://img.shields.io/badge/Windows-Setup%20v1.0.0-blue.svg)](https://github.com/Device-xin/Music-Studio/releases/latest)
[![Docker Hub](https://img.shields.io/badge/Docker-k01ng%2Fmusic--studio-2496ED.svg)](https://hub.docker.com/r/k01ng/music-studio)
[![License](https://img.shields.io/badge/社区版-免费可用%20·%2030天全功能体验-emerald.svg)](#-社区版与会员版说明)

</div>

---

## 为什么做这个工具

平时喜欢在本地和 NAS 上攒无损歌库，前后也试过不少音乐刮削工具，但用下来总有些不太顺手的地方：
- 网上找来的歌命名五花八门（`01.歌名-歌手`、`[歌手]歌名`、甚至带一堆网站前缀），很多工具直接识别不到；
- 刮出来的歌词时间轴对不上，外文歌（日韩/欧美）也经常只有原文没有中文翻译；
- 老歌曲的 ID3 标签动不动就是 `ÃÂæç` 编码乱码，或者歌名和歌手写反了；
- 同一首歌存了 MP3、M4A、FLAC 几个版本，想整理归档和去重全靠手动翻文件夹；
- 歌曲多了资源占用太大出现卡死的情况，扫描和刮削都太慢；
- 管理界面的排版各类功能较乱；
- 不能实时听歌进行修正；
- 收费的刮削软件太贵（这是我的问题。。。）

于是自己动手写了 **Music Studio**——专门解决本地曲库从「扫描入库 → 智能刮削 → 人工微调 → 整理归档 → 本地试听」这一整条链路，尽量做到省心、准确、不折腾。
我自己的歌单本身比较杂乱，各种风格语言的都有，经过我自己的测试识别率大概在 99% 以上，仅有少许的歌曲缺少部分元数据。
<img width="1173" height="492" alt="image" src="https://github.com/user-attachments/assets/a125ad2a-b03a-4983-b048-979ace5a3cdd" />

---

## 核心刮削与整理能力展示

### 1. 曲库工作台：多路径入库、全格式支持，缺什么一目了然
- **19 种音频格式全面支持**：支持 `FLAC`、`MP3`、`M4A`、`MP4`、`AAC`、`ALAC`、`OGG`、`OGA`、`OPUS`、`WAV`、`AIFF`、`AIF`、`APE`、`WV`、`WMA`、`DSF`、`DFF`、`MKA`、`WEBM`。
- **万级曲库极速增量扫描**：多目录并行遍历 + 批量事务入库，已入库未修改文件毫秒跳过，支持在设置中配置多个曲库路径同时扫描。
- **工作流自动分组**：系统自动检测标题、歌手、专辑、封面、内嵌/外挂歌词、外文翻译和编码状态，按左侧 **「① 缺基础信息 / ② 外文缺翻译 / ③ 待人工确认 / ④ 未匹配 / 已完成」** 自动分组，不用在几千首歌里大海捞针。

![曲库总览](docs/screenshots/library.png)

### 2. 曲库健康度控制台与 NAS 自动守护
- 随时查看整体刮削完成度与各状态占比分布。
- 内置 **后台文件守护**：NAS 或本地目录放入新歌后自动静默检测（带文件大小稳定性校验，避免写入一半误扫），可开启自动刮削新曲。

![控制台仪表盘](docs/screenshots/dashboard.png)

### 3. 一键智能批量刮削与广告水印清理
- **智能文件名解析**：自动拆分误填的「歌名-歌手」、去除 `01.` 音轨号和 `[FLAC]`/`(320k)` 等杂项前缀。
- **灵活写入策略**：支持「仅补全缺失字段」或「覆盖写入」，支持音频内嵌歌词（含 FLAC / MP3 / M4A / WAV / AIFF / APE / WavPack / OGG / WMA）与同名 `.lrc` 双写。
- **广告水印自动过滤**：自动清理标签与歌词中夹带的推广网址、`QQ群`、`微信`、`公众号` 等水印文本（支持自定义过滤关键词）。
- **预览试跑模式**：支持先打分不改文件，确认效果后再正式写入。

![一键智能刮削配置](docs/screenshots/scrape_modal.png)

### 4. 多源精准匹配与手动挑选
- 聚合网易云、QQ 音乐、酷狗、酷我、咪咕、iTunes、Deezer、MusicBrainz、Spotify 等多数据源评分排序。
- 遇到同名翻唱、Live 或特殊版本时，可在单曲侧栏打开「在线精准刮削」，对比各源专辑、时长、封面与歌词片段，手动选择「仅补全缺失」或「覆盖应用」。

![多源候选匹配](docs/screenshots/detail_candidates.png)

### 5. 单曲属性编辑、歌词时间轴微调与一键撤销
- 支持实时编辑标签、上传/替换高清封面、修改文件名。
- 内置 `±0.5s / ±2s` 歌词时间轴微调，每次修改都会自动留存历史快照，改错了随时一键撤销回滚。

![单曲详情编辑](docs/screenshots/detail_edit.png)

### 6. 文件规范整理、乱码修复与安全归档
- **目录与命名整理**：内置扁平单层、按歌手分目录、`歌手/专辑/音轨` 等模板，移动/重命名时自动同步同名 `.lrc` 歌词文件。
- **诊断与清理工具箱**：一键修复 ID3 `ÃÂæç` 编码乱码、纠正标题/歌手反写、检测并隔离破损音频流、普通模式智能去重（优先保留 FLAC 等更高音质，自动移入安全隔离区而非直接粗暴删除）。

![文件整理归档](docs/screenshots/organize.png)

### 7. 内置全能本地播放器（支持全屏沉浸与托盘常驻）
- 双击列表或点击左侧 **「打开播放器」** 即可边听边修正标签，浏览器原生不支持的 `APE / WMA / AIFF / DSF` 等格式也可自动转码直接播放。
- 支持动态滚动双语歌词、点击歌词跳转进度、热评查看、按 `I` 一键进入**全屏沉浸模式**，Windows 桌面版还支持**最小化到系统托盘**后台继续播放。

![内置本地播放器](docs/screenshots/player.png)

---

## 快速使用（到手即用）

### 方式一：Windows 桌面安装版（推荐，零依赖开箱即用）
<img width="3828" height="1689" alt="image" src="https://github.com/user-attachments/assets/0051d1b2-f88d-4ac3-8e9e-7d8b7738eedf" />
无任何捆绑、外联和发送测试数据等等恶意行为，请大佬们放心使用。

1. 前往 [**Releases 页面**](https://github.com/Device-xin/Music-Studio/releases/latest) 下载 `MusicStudio-Setup-1.0.0.exe`。
2. 双击安装（支持中文向导，默认创建桌面快捷方式），内置完整运行环境，**无需安装 Python 或打开外部浏览器**。
3. **选择曲库目录**：
   - 本地磁盘：点击顶部 **「📁 选择目录」** 直接选中本机文件夹（如 `D:\Music`）。
   - 连接 NAS 共享曲库：在 Windows「此电脑 → 映射网络驱动器」将 NAS 音乐目录（如 `\\192.168.5.4\music`）映射为盘符（如 `Z:\`），然后在软件中选择 `Z:\` 即可直接管理 NAS 曲库。
   - 如有多块硬盘或多个文件夹，可在 **「系统设置 → 常规与目录 → 额外曲库目录」** 添加多个路径同时扫描。
4. 点击顶部 **「增量扫描」** 等待索引完成后，点击 **「一键智能刮削」** 即可全自动补全曲库。
5. **托盘与播放**：关闭窗口时可选择「隐藏到托盘」（后台继续播放与守护）或「直接退出」；播放页面按 `I` 可进入全屏沉浸模式。

---

### 方式二：NAS 图形化界面部署（零命令行，群晖 / 威联通 / 极空间 / 飞牛通用）

不需要会用 SSH 或敲命令，直接在 NAS 的 Docker 管理面板点几下即可完成部署（以**群晖 Container Manager** 为例，其他 NAS 操作完全一致）：

1. **创建配置文件夹**：打开 NAS「File Station」，在 `docker` 共享文件夹下新建 `music-studio/config` 目录（例如 `/volume2/docker/music-studio/config`），用来持久化保存数据库、设置与会员激活状态。
2. **拉取镜像**：打开「Container Manager → 注册表」，搜索 **`k01ng/music-studio`**，选择 `latest` 标签下载。
   > 若 NAS 拉取 Docker Hub 较慢，可在「映像 → 新增 → 从 URL 添加」直接填写：`ghcr.io/device-xin/music-studio:latest`
3. **创建并配置容器**（点击「运行」或「新增项目」）：
   - **容器名称**：`music-studio`（勾选「启用自动重新启动」）
   - **端口设置**：本地端口 **`8877`** → 容器端口 **`8080`**（TCP）
   - **存储空间（挂载卷）**：
     - 你的音乐文件夹（如 `/volume1/music`） → 装载路径 **`/music`**（权限选 **读/写**，这样才能写入标签和整理文件）
     - 刚建的配置目录（如 `/volume2/docker/music-studio/config`） → 装载路径 **`/config`**（权限选 **读/写**）
     - *（可选）如果有第二个音乐盘，再加一条挂载到 `/music2`，进入网页后在「系统设置 → 额外曲库目录」添加 `/music2` 即可*
   - **环境变量**：
     - `MUSIC_SCRAPER_MUSIC_DIR` = `/music`
     - `MUSIC_SCRAPER_CONFIG_DIR` = `/config`
     - `TZ` = `Asia/Shanghai`
4. **启动访问**：点击完成启动容器，等待约 10 秒，在浏览器打开 **`http://<你的NAS_IP>:8877`**，首次打开按提示设置管理员账号和密码即可开始扫描刮削！

---

### 方式三：Docker 命令行 / Compose 部署（适合 Linux / 软路由 / 群晖 SSH）

支持 `linux/amd64` 与 `linux/arm64` 双架构：

#### 1. 一键 `docker run` 启动
```bash
# 1. 创建配置持久化目录
mkdir -p ./music-studio-config

# 2. 启动容器（将 /你的音乐目录 替换为实际路径，如 /volume1/music）
docker run -d \
  --name music-studio \
  --restart unless-stopped \
  -p 8877:8080 \
  -v /你的音乐目录:/music \
  -v ./music-studio-config:/config \
  -e MUSIC_SCRAPER_MUSIC_DIR=/music \
  -e MUSIC_SCRAPER_CONFIG_DIR=/config \
  -e TZ=Asia/Shanghai \
  k01ng/music-studio:latest
```

#### 2. 使用 `docker-compose.yml`（推荐）
下载本仓库的 [docker-compose.yml](docker-compose.yml) 或新建同内容文件（备选镜像 `ghcr.io/device-xin/music-studio:latest`）：

```yaml
services:
  music-studio:
    image: k01ng/music-studio:latest
    container_name: music-studio
    restart: unless-stopped
    ports:
      - "8877:8080"
    volumes:
      - /你的音乐目录:/music
      - ./config:/config
      # 如有多个音乐目录可追加挂载，并在网页「系统设置 -> 额外曲库目录」中添加 /music2
      # - /你的第二个音乐目录:/music2
    environment:
      - MUSIC_SCRAPER_MUSIC_DIR=/music
      - MUSIC_SCRAPER_CONFIG_DIR=/config
      - TZ=Asia/Shanghai
```

在 `docker-compose.yml` 所在目录执行：
```bash
docker compose up -d
```
启动后浏览器访问 `http://<你的设备IP>:8877`，首次打开设置管理员账号即可使用。

#### 日常更新到最新版
```bash
docker compose pull && docker compose up -d
```

---

## 🎵 社区版与会员版说明

- **社区版（免费体验）**：下载安装包或拉取 Docker 镜像即可直接免费使用，提供 **30 天全功能免费体验**（ps. 重复部署可以无限用，主要防止滥用），包含多路径曲库扫描（支持 19 种音频格式）、智能批量刮削、双语歌词、广告水印清理、文件整理、重复清理与全屏沉浸播放。
- **会员版（永久离线授权 + 持续更新）**：
  1. 在软件左侧栏底部或 **「关于系统」** 页面查看并一键复制当前设备的 **机器码**（格式为 `MS-XXXX-XXXX-XXXX`）。
  2. 联系作者或加群聊（激活码是免费获取的，大佬们觉得好用的话可以请我喝个小咖啡 hhh）获取对应机器码的 **离线激活码**（`MS1-...`）。
  3. 填入激活码点击激活即可升级为 **会员版**：**支持 NAS / Windows 完全断网环境下永久离线使用，并享受后续全部持续更新**；激活后侧边栏提示框会自动隐藏，授权信息收纳在「关于系统」中。
  4. 重装或重建容器只要保留配置目录（`/config`）即可继续保持会员版状态。

---

## 常见问题

- **Windows 桌面版支持多个目录或 NAS 网络盘吗？**
  支持。先在 Windows 中将 NAS 共享文件夹映射为磁盘（如 `Z:\`），在软件顶部 **「📁 选择目录」** 选择主目录；如需同时管理多块硬盘或多个文件夹，打开 **「系统设置 → 常规与目录 → 额外曲库目录」** 即可添加多个路径一起扫描入库。
- **为什么我一键刮削显示成功了，全量重扫后某首歌又回到「缺基础信息」？**
  通常是因为该曲目属于纯音乐或冷门曲目，在线数据源本身没有提供歌词/封面，所以文件依然缺少该项元数据。新版已保持刮削与重扫状态严格一致（会提示「部分补全」）；若确认该曲目无需歌词（例如纯音乐），可在右侧详情点击标记为 **「纯音乐 / 忽略」**，之后就不会再出现在缺失列表中。
- **正在播放的歌曲删除失败怎么办？**
  由于音频流正在占用文件句柄，Windows/NAS 会暂时锁定文件。新版在删除当前播放曲目时会自动先停止播放并释放流句柄，同时后台支持多次重试解锁，可放心直接删除。
- **APE / WMA / AIFF / DSF 这些冷门无损格式能直接在软件里听吗？**
  可以。软件原生支持 19 种音频格式的扫描与标签读写；播放时遇到浏览器不原生支持的无损格式，后台会自动调用 `ffmpeg` 转码并缓存音频流，在播放器中直接秒播。
- **Docker 版怎么保留数据、配置与激活状态进行升级？**
  数据库、设置、账号与设备标识（`.device_id`）及激活凭证（`license.key`）全部保存在 `/config` 挂载目录中。拉取新镜像重建容器时，只要保留原 `-v ./config:/config` 映射，已刮削记录、设置和会员版激活状态都会完整保留，机器码也不会变化。
- **国内拉取 Docker Hub 镜像很慢或失败怎么办？**
  可以将镜像地址替换为备选 GitHub 容器源 **`ghcr.io/device-xin/music-studio:latest`**，或者在 NAS 的 Docker/Container Manager 设置中配置国内镜像加速地址。
- **桌面版关闭后怎么后台播放？迷你悬浮播放器收起后在哪找？**
  点击右上角 `×` 关闭窗口时可选择 **「隐藏到托盘」**（双击托盘图标恢复，右键托盘菜单可切换或退出）；左侧栏「音乐中心」下方新增了常驻 **「打开播放器」** 按钮，随时一键唤起播放页面，按 `I` 即可进入全屏沉浸模式。
- **遇到刮削不准的奇怪文件名或乱码怎么办？**
  欢迎把文件名格式发到 Issues 或交流群里，后续版本会持续补充规整规则。

---

## 💬 反馈建议与交流群

这个工具还在持续打磨中，**非常欢迎各种建议和反馈**！无论是：
- 遇到识别不了的奇葩文件名格式、歌词错位或编码乱码；
- 希望新增的功能、界面交互改进或 NAS 适配问题；
- 使用过程中的 Bug 或吐槽。

都欢迎直接通过以下方式联系：
- **GitHub Issues**：[提交问题或功能建议](https://github.com/Device-xin/Music-Studio/issues)
- **讨论交流群**（欢迎进群唠嗑、提需求、晒曲库，或获取离线激活码，别聊太敏感把我送进去就行）：

  <img src="docs/screenshots/group_qr.png" width="240" alt="Music Studio 讨论交流群" />

---

## ⭐ 如果对你有帮助，欢迎点个 Star！

如果 **Music Studio** 帮你省下了大量手动整理曲库的时间，欢迎在右上角点亮一颗 **Star ⭐** 支持一下！你的每一颗 Star 都是项目持续迭代的最大动力：

- **持续更新**：后续还会陆续推出更多实用新功能与体验优化（包括更智能的刮削策略、更丰富的曲库整理工具、桌面端与 NAS 端协同体验提升等）。
- **欢迎关注**：点击右上角 **Watch** / **Star** 即可第一时间获取版本更新与新功能推送。
