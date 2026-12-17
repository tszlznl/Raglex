<p align="center">
  <img src="docs/screenshots/cover-zh.png" alt="Raglex — 原生离线优先视觉素材库与无限灵感白板" width="100%" />
</p>

<p align="center">
  <a href="README.md">English</a> &nbsp;·&nbsp;
  <a href="README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp;
  <a href="README.zh-CN.md"><strong>简体中文</strong></a> &nbsp;·&nbsp;
  <a href="README.ja.md">日本語</a> &nbsp;·&nbsp;
  <a href="https://raglex.sorai.tw">官方网站</a> &nbsp;·&nbsp;
  <a href="https://raglex.sorai.tw/docs">使用文档</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://shieldcn.dev/github/license/Batkixni/Raglex.svg?variant=secondary" alt="License: MPL 2.0" /></a>
  <a href="https://github.com/Batkixni/Raglex/stargazers"><img src="https://shieldcn.dev/github/stars/Batkixni/Raglex.svg?variant=secondary" alt="GitHub Stars" /></a>
  <img src="https://shieldcn.dev/badge/Version-v0.5.1-FF5C33.svg" alt="v0.5.1" />
  <img src="https://shieldcn.dev/badge/Go-1.27+-00ADD8.svg" alt="Go 1.27+" />
  <img src="https://shieldcn.dev/badge/UI-MyGo_Native-FF5C33.svg" alt="MyGo Native UI" />
  <img src="https://shieldcn.dev/badge/Platform-macOS_%7C_Windows_%7C_Linux-3F3F46.svg" alt="Platforms" />
</p>

<div align="center">
  <a href="https://awesomemygo.dev/apps/raglex">
    <img src="https://awesomemygo.dev/badge.svg" alt="Listed on Awesome MyGo">
  </a>
</div>

<p align="center">
  <strong>开源、100% 纯原生打造的视觉素材管理库、本机 AI 以图搜图与无限参考白板 —— 以 Go + MyGo 开发。</strong><br/>
  零 Electron、预设索引不拷贝、零遥测追踪，你的文件永远留在你自己的硬盘里。
</p>

---

## 界面预览

| 原生素材库与右侧检阅栏 | 项目工作区与白板实时缩略图 |
| :---: | :---: |
| <img src="docs/screenshots/inspector.png" alt="原生素材库与右侧检阅栏" width="100%" /> | <img src="docs/screenshots/project.png" alt="项目工作区与白板实时缩略图" width="100%" /> |

| 无限灵感白板工作室 | 永远置顶浮动参考窗口 |
| :---: | :---: |
| <img src="docs/screenshots/board.png" alt="无限灵感白板工作室" width="100%" /> | <img src="docs/screenshots/refwin.png" alt="永远置顶浮动参考窗口" width="100%" /> |

---

## 内核特色

### 1. 100% 原生极速性能（拒绝 Electron）
- 以 **Go + [MyGo](https://github.com/egoist/mygo)** 与嵌入式 **bbolt** 编译为单一 **约 21 MB 原生可执行文件**，冷启动极快、内存占用极低。
- 内置窗口虚拟化渲染，面对数万笔素材依旧流畅卷动。
- 深度贴合各系统原生视觉：Windows 11 Acrylic 毛玻璃与 Snap Layouts、macOS Vibrancy 与原生窗口控制键、以及完整 Linux 支持。

### 2. 非破坏性「索引不拷贝」—— 文件永远属于你
- **预设采用「索引（Index）」模式：完全不拷贝、不搬动你硬盘上的源文件案**，零空间浪费、零封闭格式锁死。
- 也支持依需求切换 **索引（Index）**、**捷径链接（Symlink）**、**拷贝（Copy）** 与 **移动（Move）** 四种导入策略。
- 预设删除只移除数据库索引，不动源文件案；若真的想清理硬盘，删除弹窗内提供明确勾选的**「同时永久删除硬盘上的实体文件」**防呆选项。

### 3. 无限参考白板 & 永远置顶浮动参考窗口
- GPU 加速无限画布，支持流畅缩放平移、多选对齐、群组、画框（Frame）、手绘标记笔、箭头与自动换行文字笔记。
- 随时将白板弹出为**半透明永远置顶浮动参考窗口**（可调透明度、缩放与灰阶查看），搭配 Blender、Photoshop、Figma、Clip Studio 创作超顺手。

### 4. 本机视觉 AI Embedding 相似搜图、主色票与离线 AI 自动标记
- **内置本机视觉 AI Embedding 引擎**：在你的电脑上直接计算图片视觉特征矢量与感知哈希，支持**以图搜图**与**寻找相似素材**，100% 离线运行。
- **OKLab 智能主色票提取**：自动为每张素材分析 5 组代表色，点击色点立即拷贝 HEX，或直接以颜色筛选全库灵感。
- **选配本机 AI 自动分类（Ollama / Laya）**：可串接自己的本机视觉语言模型提供非侵入式标签建议，图片绝不外传第三方云端。

### 5. 平行阶层文件夹、标签树、版本堆栈与全媒体支持
- **平行阶层文件夹**与**阶层标签树**（支持 8 色继承与拖曳整理）、**版本堆栈（Stacks）**、**监控文件夹（Watch Folders）**自动收档，以及支持实时预览与复原的**规则式批量重命名**。
- **Bento / 瀑布流 Masonry / 网格 Grid** 三种查看、空白键快速预览（Quick Look），并原生支持图片、视频（**随附静态 `ffmpeg`**）、相机 RAW（`CR3`/`ARW`/`NEF`/`RAF`/`NAF`/`DNG`）、SVG、字体、音频与 PDF。

### 6. 浏览器伴侣扩充（Chrome / Edge / Brave / Arc / Firefox / Zen）
- 网页右键一键存图并自动记录来源网址与标题、批量扫描收集整页图片，并内置**离线收件文件夹**（即使没开 Raglex 也能先存图，下次启动自动导入）。
- 完整图文说明：[`docs/BROWSER_EXTENSION.md`](docs/BROWSER_EXTENSION.md) · 在线文档：[raglex.sorai.tw/docs](https://raglex.sorai.tw/docs#extension)

### 7. Self-Host 自架零知识端对端加密同步 & 6 码跨设备传档
- 一行 Docker 指令即可在自家 NAS、家用主机或 VPS 架设完全属于自己的开源同步服务器（`deploy/docker-compose.yml` + `raglex-server`），同时支持 **Cloudflare R2 / S3 / MinIO**、手机 `/mobile` PWA 与 MCP Server。
- **预设打开 AES-256-GCM 零知识端对端加密（E2EE）**：自动在本机产生 256-bit 随机 AES 密钥（`rglx-aes256-...`），所有个人同步文件、文件名、标签、文件夹与备注皆于本机加密后才上传，并支持**另存密钥档 / 加载密钥档**方便多设备安全复原。
- 内置**选择性文件夹同步**、**智能增量背景自动同步**（闲置轮询仅 ~150 Bytes）与 **6 码端对端加密 P2P 跨设备传档**。
- 完整架设文档：[`docs/SELF_HOST.md`](docs/SELF_HOST.md) · 在线文档：[raglex.sorai.tw/docs](https://raglex.sorai.tw/docs#self-host)

### 8. 开放插件市集 & 本机 API / MCP
- 采用标准 stdin/stdout JSON 协议，可用任意语言（Go / Python / Node.js / Rust / PowerShell / Bash）开发插件（[`docs/PLUGIN_SDK.md`](docs/PLUGIN_SDK.md)），并透过社区 PR 市集 [`Batkixni/raglex-plugins`](https://github.com/Batkixni/raglex-plugins) 一键安装。
- 内置多款选装官方插件：**Eagle Import**（`.library` / `.eaglepack` 导入）、**Smart Duplicate Finder**、**Color Palette Exporter (CSS/JSON)**、**Auto Aspect Ratio & Resolution Tagger** 与 **Markdown Notes**。
- 内置受 Access Key 保护的本机服务器（严格限制扩展与本机 CORS、`HttpOnly` 网页图库／手机 PWA）与 AI Agent **MCP Server**。

---

## 下载与安装

请前往 **[GitHub Releases](https://github.com/Batkixni/Raglex/releases/latest)** 或 **[raglex.sorai.tw](https://raglex.sorai.tw)** 下载对应版本：

| 平台 | 架构 | 文件 |
| :--- | :--- | :--- |
| **Windows** | x64 (`windows/amd64`) | `raglex-setup-0.5.1-amd64.exe`（安装版） / `Raglex-windows-amd64.zip` |
| **Windows** | ARM64 (`windows/arm64`) | `raglex-setup-0.5.1-arm64.exe`（安装版） / `Raglex-windows-arm64.zip` |
| **macOS** | Apple Silicon (`darwin/arm64`) | `Raglex-darwin-arm64.zip` |
| **macOS** | Intel (`darwin/amd64`) | `Raglex-darwin-amd64.zip` |
| **Linux** | x64 / ARM64 | `.deb`、`.rpm`、`.tar.gz` |
| **浏览器扩充** | Chromium / Firefox & Zen | `raglex-browser-extension.zip` / `raglex-firefox-extension.xpi` |
| **自架服务器 CLI** | Windows / macOS / Linux | `raglex-cli-<os>-<arch>.zip`（含 `raglex-server` 与 `raglex-mcp`） |

> [!NOTE]
> **关于 macOS 安全性提示与未签章发行版（诚实说明）**
> 本项目 100% 采用 MPL-2.0 开源、**保证绝无任何恶意代码与遥测追踪**，所有发行档皆由 GitHub Actions 公开自动编译并附带 `SHA256SUMS.txt`。
> 但因为个人开源项目目前没有额外预算购买 Apple Developer 付费开发者凭证，**macOS 用户在首次打开时会看到系统跳出「无法验证开发者 / 危险软件或已损毁」的警告提示**，这不影响正常使用；将 `Raglex.app` 放入「应用程序」后运行以下指令即可正常启动：
> ```bash
> xattr -cr /Applications/Raglex.app
> ```
> 若你对未签章的预编译可执行文件有任何安全疑虑，非常欢迎直接检阅源代码并自行从源代码编译 —— 或者选择不使用也没关系，完全尊重你的安全考量。

---

## 浏览器扩充安装教学

1. 打开 **Raglex → 偏好设置 → 分享 / 高级**，启动 **内置本机服务器**（预设 Port `47595`）并点击 **拷贝访问密钥（Access Key）**。
2. 前往 [GitHub Releases](https://github.com/Batkixni/Raglex/releases/latest) 下载 `raglex-browser-extension.zip`（Chrome / Edge / Brave / Arc）或 `raglex-firefox-extension.xpi`（Firefox / Zen）。
3. **Chrome / Edge / Brave / Arc**：将 `.zip` 解压缩到固定文件夹 → 打开 `chrome://extensions`（Edge 为 `edge://extensions`）→ 打开右上角 **开发人员模式** → 点击 **加载未封装项目** → 选择刚解压缩的文件夹。
4. **Firefox / Zen**：直接将 `.xpi` 拖入浏览器窗口安装（或打开 `about:debugging#/runtime/this-firefox` 临时加载 `manifest.json`）。
5. 点击浏览器工具列的 Raglex 图标，粘贴步骤 1 的 **Access Key** 看到绿灯连接即完成。离线收件文件夹设置请见 [`docs/BROWSER_EXTENSION.md`](docs/BROWSER_EXTENSION.md)。

---

## Self-Host 自架同步服务器快速开始

```bash
git clone https://github.com/Batkixni/Raglex.git
cd Raglex/deploy
export RAGLEX_TOKEN="$(openssl rand -hex 32)"
docker compose up -d
```

接着在 **Raglex → 偏好设置 → 账号与同步 → Self-Host** 填入服务器网址（`http://<主机IP>:47595` 或 HTTPS 反代网址）与 `RAGLEX_TOKEN` 即可连接同步。完整 HTTPS 反代、R2/S3 保存与 E2EE 密钥备份步骤请见 [`docs/SELF_HOST.md`](docs/SELF_HOST.md)。

---

## 从源代码自行编译

需要 **Go 1.27+**，全平台皆可纯 Go（`CGO_ENABLED=0`）建置：

```bash
git clone https://github.com/Batkixni/Raglex.git
cd Raglex
CGO_ENABLED=0 go tool mygo build -o build/dev
```

---

## 相关文档与隐私政策

- **官方网站与三语文档**：[raglex.sorai.tw](https://raglex.sorai.tw) · [raglex.sorai.tw/docs](https://raglex.sorai.tw/docs)
- **自架同步指南**：[`docs/SELF_HOST.md`](docs/SELF_HOST.md)
- **浏览器扩充指南**：[`docs/BROWSER_EXTENSION.md`](docs/BROWSER_EXTENSION.md)
- **插件开发 SDK**：[`docs/PLUGIN_SDK.md`](docs/PLUGIN_SDK.md) · **插件市集目录**：[`Batkixni/raglex-plugins`](https://github.com/Batkixni/raglex-plugins)
- **设计规范**：[`DESIGN.md`](DESIGN.md) · **更新日志**：[`CHANGELOG.md`](CHANGELOG.md) · **隐私权说明**：[`PRIVACY.md`](PRIVACY.md)

## 授权条款

采用 [Mozilla Public License 2.0 (MPL-2.0)](LICENSE) 开源授权。
