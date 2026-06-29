# Mineradio Kugou

Mineradio Kugou 是 Mineradio 的酷狗音乐接入开发版。项目基于 Windows Electron 桌面播放器 Mineradio，保留搜索播放、歌词舞台、粒子视觉、3D 歌单架、DIY 视觉控制台和 GitHub 更新链路，并在网易云音乐、QQ 音乐之外增加酷狗音乐第三音源骨架。

当前版本：`1.2.0`

仓库：`https://github.com/moli-xia/mineradio-kugou`

## 当前状态

这个仓库是开发测试版，不是 Mineradio 正式稳定发布仓库。

已完成：

- 酷狗音乐作为第三个 provider 接入前后端状态机。
- 后端通过 `KuGouMusicApi/main` 库内调用酷狗接口，不额外启动子服务。
- 酷狗 cookie 和设备指纹持久化，避免每次请求生成新设备标识。
- 新增 `/api/kugou/*` 路由组，覆盖登录状态、二维码登录、搜索、播放地址、歌词、用户歌单和歌单歌曲。
- 前端搜索源新增 `KG`，`All` 搜索会并发聚合网易云、QQ 音乐和酷狗音乐。
- 播放链路可识别 `provider: "kugou"`，按 `hash + albumAudioId + albumId` 请求播放地址。
- 左侧歌单和 3D 歌单架初步支持酷狗歌单展示与载入。
- 酷狗歌曲播放失败时会进入自动换源逻辑，优先查找其它平台同名同歌手版本。

仍在开发：

- 酷狗搜索上游当前可能返回 `Parameter Error 152`，路由已降级为空结果，后续需要继续修酷狗接口参数或签名。
- 酷狗红心、收藏到酷狗歌单、下载到本地还没有完整打通。
- Apple Music、Spotify、汽水音乐等 provider 尚未接入。

## 核心功能

- Windows Electron 桌面音乐播放器。
- 网易云音乐搜索、播放、歌词、登录、歌单和播客。
- QQ 音乐搜索、登录态、歌单读取和播放补源。
- 酷狗音乐第三音源开发接入。
- 歌词舞台、桌面歌词、自定义歌词和歌词布局。
- 粒子视觉预设、电影镜头、节奏分析和 DIY 视觉控制台。
- 3D 歌单架，支持常驻、动态镜头、详情页和歌单队列。
- GitHub Releases 更新检测和安装包下载入口。

## 目录结构

```text
.
├─ public/
│  ├─ index.html              # 主 UI、CSS、播放器、歌词、粒子、3D 歌单架
│  └─ vendor/                 # 本地前端依赖
├─ desktop/                   # Electron main / preload
├─ build/                     # 打包资源、NSIS 安装器脚本
├─ docs/                      # 项目记忆、视觉边界、发布说明
├─ KuGouMusicApi/             # 酷狗音乐 API 库，作为库 require
├─ server.js                  # 本地 API 服务、音乐源、更新链路
├─ dj-analyzer.js             # 节奏/音频分析
├─ package.json               # 版本、脚本、electron-builder 配置
└─ CHANGELOG.md               # 更新说明
```

## 开发运行

需要 Windows、Node.js 和 npm。

```powershell
npm install
npm start
```

常用检查：

```powershell
node --check server.js
node --check desktop/main.js
```

前端主逻辑在 `public/index.html`，文件很大，修改时建议用 `rg` 精确定位已有函数和状态。

## 打包 Windows 安装包

```powershell
npm run build:win
```

产物位于 `dist/`：

- `Mineradio-1.2.0-Setup.exe`
- `Mineradio-1.2.0-Setup.exe.blockmap`
- `latest.yml`
- `win-unpacked/`

`dist/`、`node_modules/`、本地 cookie、设备指纹和更新缓存都不应提交到 Git。

## 酷狗接入说明

酷狗 API 通过 `KuGouMusicApi/main` 程序化入口调用。不要 require `KuGouMusicApi/app.js`，它是 CLI 启动入口，会启动独立服务。

后端会持久化：

- `.kugou-cookie`
- `.kugou-device.json`

Electron 运行时会把它们放到用户数据目录。开发目录中的同名文件仅用于本地调试，必须保持忽略。

酷狗歌曲结构会保留：

- `provider: "kugou"`
- `hash`
- `albumAudioId`
- `albumId`

播放地址必须走：

```text
/api/kugou/song/url?hash=...&albumAudioId=...&albumId=...
```

不要把酷狗歌曲误当成网易云歌曲走 `/api/song/url?id=hash`。

## 第三方平台与版权说明

Mineradio Kugou 不是网易云音乐、QQ 音乐、酷狗音乐或腾讯音乐娱乐集团的官方客户端，也不隶属于任何音乐平台。

本项目中的第三方平台接入仅用于个人学习、本地客户端体验和用户自有账号的播放辅助。请遵守对应平台的用户协议、版权规则和会员权益规则。本项目不会提供绕过付费、绕过会员、破解音质或重新分发音乐内容的能力。

## 用户数据与隐私

登录 Cookie、搜索历史、自定义封面、自定义歌词、节奏分析缓存、酷狗设备指纹等数据只应保存在本机用户数据目录或本地存储中，不应提交到仓库。

更多说明见 [PRIVACY.md](./PRIVACY.md)。

## 授权

Copyright (C) 2026 Mineradio contributors.

本项目采用 GPL-3.0 授权。详见 [LICENSE](./LICENSE)。
