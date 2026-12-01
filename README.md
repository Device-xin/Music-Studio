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
- 同一首歌存了 MP3、M4A、FLAC 几个版本，想整理归档和去重全靠手动翻文件夹。
- 歌曲多了资源占用太大出现卡死的情况，扫描和刮削都太慢
- 管理界面的排版各类功能较乱
- 不能实时听歌进行修正
- 收费的刮削软件太贵（这是我的问题。。。）

于是自己动手写了 **Music Studio**——专门解决本地曲库从「扫描入库 → 智能刮削 → 人工微调 → 整理归档 → 本地试听」这一整条链路，尽量做到省心、准确、不折腾。
我自己的歌单本身比较杂乱，各种风格语言的都有，经过我自己的测试识别率大概在99%以上，仅有少许的歌曲缺少部分元数据。
<img width="1173" height="492" alt="image" src="https://github.com/user-attachments/assets/a125ad2a-b03a-4983-b048-979ace5a3cdd" />

---

## 核心刮削与整理能力展示

### 1. 曲库工作台：缺什么一目了然
扫描目录后，系统会自动检查每首歌的标题、歌手、专辑、封面、内嵌/外挂歌词、外文翻译和编码状态，并按左侧 **「① 缺基础信息 / ② 外文缺翻译 / ③ 待人工确认 / ④ 未匹配 / 已完成」** 自动分组，不用在几千首歌里大海捞针。

![曲库总览](docs/screenshots/library.png)

### 2. 曲库健康度控制台
随时查看整体刮削完成度与各状态分布，支持增量扫描与定时监测新文件。

![控制台仪表盘](docs/screenshots/dashboard.png)

### 3. 一键智能批量刮削
支持按范围批量刮削（仅补全缺失字段或覆盖写入），自动拆分误填的「歌名-歌手」标题，支持内嵌标签与同名 `.lrc` 歌词双写，还可以先开「预览模式」只打分不改文件，放心后再写入。

![一键智能刮削配置](docs/screenshots/scrape_modal.png)

### 4. 多源精准匹配与手动挑选
遇到同名翻唱或 Live 版本，可以打开单曲侧栏「在线精准刮削」，对比多音源返回的专辑、时长与歌词片段，手动选择「仅补全缺失」或「覆盖应用」。

![多源候选匹配](docs/screenshots/detail_candidates.png)

### 5. 单曲属性编辑、歌词时间轴微调与撤销
支持直接修改标签、更换高清封面、以 `±0.5s / ±2s` 调整歌词快慢，并且每次修改都会留存历史快照，改错了随时一键撤销。

![单曲详情编辑](docs/screenshots/detail_edit.png)

### 6. 文件规范整理与安全归档
内置多种常用目录与命名模板（扁平单层、按歌手分文件夹、歌手/专辑/音轨），重命名时自动同步移动同名 `.lrc` 歌词文件；另附带乱码修复、破损音频流检测与普通模式重复歌曲清理（自动保留更高音质）。

![文件整理归档](docs/screenshots/organize.png)

### 7. 内置本地播放器
双击列表即可在软件内直接试听本地曲库，支持同步滚动歌词与点击歌词跳转进度。

![内置本地播放器](docs/screenshots/player.png)

---

## 快速使用

### 方式一：Windows 桌面安装版（推荐）
1. 前往 [**Releases 页面**](https://github.com/Device-xin/music-studio/releases/latest) 下载 `MusicStudio-Setup-1.0.0.exe`。
2. 双击安装后从桌面快捷方式启动，内置独立运行环境，**不依赖外部浏览器或 Python**。
3. 点击顶部 **「📁 选择目录」**，可直接选择本机磁盘或 Windows 网络映射盘或者本地磁盘（如 `Z:\`,可以将nas中的共享文件夹映射成磁盘来进行管理）开始扫描与刮削。

### 方式二：Docker / NAS 部署（无需下载任何文件）
支持 `linux/amd64` 与 `linux/arm64`（群晖、威联通、极空间、软路由等均适用）：

```bash
docker run -d \
  --name music-studio \
  --restart unless-stopped \
  -p 8877:8080 \
  -v /你的音乐目录:/music \
  -v ./config:/config \
  -e MUSIC_SCRAPER_MUSIC_DIR=/music \
  -e MUSIC_SCRAPER_CONFIG_DIR=/config \
  -e TZ=Asia/Shanghai \
  k01ng/music-studio:latest
```

或使用 `docker-compose.yml`（备选镜像 `ghcr.io/device-xin/music-studio:latest`）：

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
    environment:
      - MUSIC_SCRAPER_MUSIC_DIR=/music
      - MUSIC_SCRAPER_CONFIG_DIR=/config
      - TZ=Asia/Shanghai
```

启动后浏览器访问 `http://<你的设备IP>:8877`，首次打开按提示设置管理员账号即可使用。

---

## 🎵 社区版与会员版说明

- **社区版（免费体验）**：下载安装包或拉取 Docker 镜像即可直接免费使用，提供 **30 天全功能免费体验**（ps.重复部署可以无限用，主要防止滥用），包含多路径曲库扫描（支持 FLAC / MP3 / WAV / APE / WV / OGG / OPUS / WMA / AIFF / DSF 等 19 种音频格式）、智能批量刮削、双语歌词、广告水印清理、文件整理、重复清理与全屏沉浸播放。
- **会员版（永久离线授权 + 持续更新）**：
  1. 在软件左侧栏底部或 **「关于系统」** 页面查看并一键复制当前设备的 **机器码**（格式为 `MS-XXXX-XXXX-XXXX`）。
  2. 联系作者或加群聊（激活码是免费获取的，大佬们觉得好用的话可以请我喝个小咖啡hhh）获取对应机器码的 **离线激活码**（`MS1-...`）。
  3. 填入激活码点击激活即可升级为 **会员版**：**支持 NAS / Windows 完全断网环境下永久离线使用，并享受后续全部持续更新**；激活后侧边栏提示框会自动隐藏，授权信息收纳在「关于系统」中。
  4. 重装或重建容器只要保留配置目录（`/config`）即可继续保持会员版状态。

---

## 常见问题

- **Windows 桌面版支持网络盘吗？**
  支持。点击顶部 **「📁 选择目录」** 可以直接选中本机磁盘或已映射的网络盘（如 `Z:\`）。
- **Docker 版怎么保留数据升级？**
  数据库与设置都保存在 `/config` 挂载目录中，拉取新镜像重建容器时只要保留原 `-v ./config:/config` 映射，已刮削记录和配置不会丢失。
- **遇到刮削不准的奇怪文件名怎么办？**
  欢迎把文件名格式发到 Issues 或交流群里，后续版本会持续补充规整规则。

---

## 💬 反馈建议与交流群

这个工具还在持续打磨中，**非常欢迎各种建议和反馈**！无论是：
- 遇到识别不了的奇葩文件名格式、歌词错位或编码乱码；
- 希望新增的功能、界面交互改进或 NAS 适配问题；
- 使用过程中的 Bug 或吐槽。

都欢迎直接通过以下方式联系：
- **GitHub Issues**：[提交问题或功能建议](https://github.com/Device-xin/music-studio/issues)
- **讨论交流群**（欢迎进群唠嗑、提需求、晒曲库，或获取离线激活码，别聊太敏感把我送进去就行）：

  <img src="docs/screenshots/group_qr.png" width="240" alt="Music Studio 讨论交流群" />

---

## ⭐ 如果对你有帮助，欢迎点个 Star！

如果 **Music Studio** 帮你省下了大量手动整理曲库的时间，欢迎在右上角点亮一颗 **Star ⭐** 支持一下！你的每一颗 Star 都是项目持续迭代的最大动力：

- **持续更新**：后续还会陆续推出更多实用新功能与体验优化（包括更智能的刮削策略、更丰富的曲库整理工具、桌面端与 NAS 端协同体验提升等）。
- **欢迎关注**：点击右上角 **Watch** / **Star** 即可第一时间获取版本更新与新功能推送。

