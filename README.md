<div align="center">

<img src="app/resources/AppIcon_512.png" alt="光年下载 Logo" width="110" />

# 光年下载（Lightyear Download）

![Version](https://img.shields.io/badge/version-1.8.3-green)
![macOS](https://img.shields.io/badge/macOS-14%2B%20%7C%20Apple%20Silicon-blue)
![Python](https://img.shields.io/badge/Python-3.11%2B-yellow)

仿照迅雷 / IDM 交互方式的 macOS 多协议下载管理器，支持 HTTP / HTTPS / FTP / BitTorrent / 磁力链接 / HLS，可在任务运行中随时调整线程数。

作者：**黑白罗刹**

</div>

---

## 功能一览

- **多协议**：HTTP、HTTPS、FTP(S)、`.torrent` 种子文件、`magnet:` 磁力链接、HLS/m3u8 视频流；本地 `.torrent` 路径与 `file://` URL 均可直接添加
- **视频嗅探**：工具栏「视频嗅探」或 `Cmd+S`，粘贴网页地址自动提取视频源，按画质排序、勾选后批量加入下载。内置 yt-dlp 引擎（1751 个站点提取器），覆盖 YouTube、B站、抖音、微博、腾讯视频、爱奇艺、优酷、芒果 TV、西瓜视频、小红书、知乎、Vimeo、TikTok 等主流站点；今日头条 / 哔哩哔哩走内置合流解析，下载即有声音
- **登录态与防盗链**：嗅探框可粘贴 F12 的 cURL / 原始请求头，或一键读取 Firefox / Chromium Cookie；Cookie、Referer、UA 贯穿页面请求与实际下载
- **多线程分块 + 运行中改线程数**：HTTP/FTP 切块并发，1–64 线程即时增减，已下载部分不丢失；BT 按 `线程数 × 4` 设置 peer 连接上限
- **断点续传与任务恢复**：每块进度写入 `.download_meta`，退出时保存任务快照到 `~/.macdownloader/tasks.json`，下次启动自动恢复
- **失效自动换源**：资源 404/403 或 BT 长时间无节点时，按文件名自动搜索替代资源并择优重下；支持 HTTP / HTTPS / FTP / BT / 磁力 / m3u8 / `.torrent` 任意协议互转，也可右键手动触发
- **BT 完整支持**：DHT 网络、peer 连接数限制、上下行全局限速、完成后做种
- **Mac 原生体验**：中文界面、浅色现代风、菜单栏常驻图标（悬停显示实时网速）、关闭窗口可最小化到菜单栏继续后台下载、Cmd+N 新建 / Cmd+, 设置 / 右键菜单

详细版本演进见 [CHANGELOG.md](CHANGELOG.md)。

## 快速开始

### 环境要求

- macOS 14 及以上 + Apple Silicon（M 系列）—— PySide6 6.12 与 libtorrent 2.1 均要求 macOS 14+ / arm64
- Python 3.11+（开发验证环境为 Python 3.13）

### 源码运行

```bash
git clone <你的仓库地址>
cd MacDownloader

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

python -m app.main
# 或直接双击 启动下载器.command（需已建好 .venv）
```

国内网络安装 PySide6 较慢时，可指定镜像源：

```bash
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple -r requirements.txt
```

### 打包成独立 .app

```bash
./打包.command v183
# 产物：dist_v183/光年下载.app，可直接双击运行
```

打包生成的 `.app` 不依赖本机 Python 环境，可复制到其他 Apple Silicon Mac 使用。首次打开若被 macOS 拦截：右键 → 打开，或在「系统设置 → 隐私与安全性」中允许。

> 打包输出使用独立目录 `dist_<版本>`，避免覆盖旧目录时触发 macOS 批量删除确认；`MacDownloader.spec` 中已显式收集 libtorrent 动态库与 yt-dlp 全部子模块，不要随意删减。

## 目录结构

```
MacDownloader/
├── app/
│   ├── main.py                 程序入口
│   ├── version.py              名称 / 版本 / 作者
│   ├── core/
│   │   ├── task.py             统一任务模型
│   │   ├── http_downloader.py  HTTP/HTTPS/FTP 多线程分块内核
│   │   ├── bt_downloader.py    libtorrent BT 内核
│   │   ├── hls_downloader.py   HLS/m3u8 分片下载 + 解密合并
│   │   ├── hls.py              HLS 播放列表解析
│   │   ├── video_sniffer.py    视频地址嗅探内核（内置解析 + yt-dlp 引擎）
│   │   ├── browser_cookies.py  cURL 解析 + 浏览器 Cookie 读取
│   │   ├── resource_finder.py  失效换源：关键词提取 + 多源搜索 + 评分排序
│   │   ├── sniffer.py          浏览器插件本地嗅探服务
│   │   └── manager.py          任务调度 + Qt 信号桥接
│   ├── ui/
│   │   ├── main_window.py      主窗口 / 任务列表
│   │   ├── dialogs.py          新建任务 / 设置 / 线程数对话框
│   │   ├── sniff_dialog.py     视频嗅探对话框
│   │   ├── menubar_icon.py     macOS 系统菜单栏图标 + 实时网速
│   │   ├── icons.py            图标路径解析 + 自绘工具栏图标
│   │   └── style.py            浅色现代风 QSS 样式
│   └── resources/
│       └── AppIcon.icns        应用 LOGO（下载方向箭头）
├── browser/                    Firefox 扩展 / Safari 书签小工具（见 browser/安装说明.md）
├── gen_icon.py                 重新生成 LOGO 的脚本（可选）
├── gen_menubar_icon.py         重新生成菜单栏图标的脚本（可选）
├── MacDownloader.spec          PyInstaller 打包配置
├── requirements.txt
├── 启动下载器.command          源码方式启动
├── 打包.command                一键生成 .app
├── test_core.py / test_manager.py / test_sniffer.py   自测脚本
└── CHANGELOG.md
```

## 使用要点

1. **新建任务**：点工具栏「新建任务」或 `Cmd+N`，粘贴地址（每行一个，支持批量），设置线程数与保存目录。本地 `.torrent` 文件路径或 `file://` URL 也可以直接粘贴。
2. **调整线程数**：下载中双击「线程数」单元格，或选中任务后点工具栏「线程数」按钮 / 右键菜单，输入 1–64 即时生效。
3. **暂停 / 继续**：工具栏按钮或右键菜单；暂停时进度自动落盘。
4. **视频嗅探**：`Cmd+S` 打开嗅探窗口 → 粘贴视频网页地址（也可直接粘贴 m3u8/mp4 直链）→「开始嗅探」→ 按画质从高到低列出候选 → 勾选 →「下载选中」。HLS 视频下载分片并自动合并为 `.ts` 文件（QuickTime / VLC / IINA 均可播放）。
5. **需要登录的站点**：先在浏览器登录，点嗅探框【从浏览器读取】（Firefox / Chromium 可用）；新版 Safari 读不到时，在浏览器 F12 →「网络」→ 刷新 → 筛 `m3u8`/`mp4` → 右键「复制为 cURL」→ 点【粘贴 cURL】，程序会自动识别直链或嗅探页面并注入 Cookie / Referer。
6. **失效自动换源**：可在设置里开关、调整次数与超时；换源期间显示青色「换源中…」。注意：搜索结果来自公开源，请自行甄别资源内容；换源后会清除原站 Cookie。
7. **查看出错原因**：状态列显示「出错」时，鼠标悬停该单元格可看到具体错误、错误码解释、原始/当前地址与处理建议。
8. **关闭窗口**：弹窗选择「最小化到菜单栏」（下载继续，点 Dock 图标或菜单栏图标都能恢复）或「退出程序」；`Cmd+Q` 直接退出。

### 线程数怎么选

| 场景 | 建议 |
|---|---|
| 普通 HTTP 直链（支持 Range） | 8–16 |
| FTP 服务器 | 4–8（过多连接可能被服务器拒绝） |
| 不支持 Range 的服务器 | 自动降为 1，手动调高无效 |
| BT 种子 | 8 左右（实际连接数 = 线程数 × 4） |

线程数不是越高越好：过高会触发服务器限流 / 封禁，也会增加内存和文件句柄占用。

## 自测

```bash
# 核心多线程下载 / 断点续传（本地起 HTTP 服务，需 requests）
python3 test_core.py

# 视频嗅探映射 / m3u8 展开 / Cookie 注入（23 项）
python3 test_sniffer.py

# 管理器 file:// 种子识别 / 协议分发（18 项，需 PySide6）
./.venv/bin/python test_manager.py
```

## 已知限制

- **抖音**：有 JS 反爬签名（`Uifid` / `s_v_web_id` / `ttwid`），必须由真实浏览器执行其 JS 生成，纯代码（含 yt-dlp）无法自动绕过，直接粘贴分享链接必然失败；Safari Cookie 受系统加密读不到。可行做法：用 Chrome/Edge 打开视频 → F12「网络」→ 刷新 → 筛 `mp4`（或 `aweme/detail`）→ 右键「复制为 cURL」→ 点【粘贴 cURL】，程序会自动识别视频直链或注入签名 Cookie 后嗅探。抖音 CDN 直链（douyinvod 等，通常无 `.mp4` 后缀）也能识别。
- **DASH 站点**（如 B站番剧、YouTube 高清）：yt-dlp 可能只返回音视频分离的纯视频轨，结果会标注「无声」，下载后为无声画面；B站普通视频走内置合流接口，不受此影响。
- **站点覆盖**：取决于 yt-dlp 的提取器（当前 1751 个）；少数站点（如快手、微信视频号）尚无提取器，需通过「粘贴 cURL」手动抓取。yt-dlp 为可选依赖，未安装时自动回退到内置头条/B站解析与通用扫描。
- **需登录鉴权的站点**：需先带入有效 Cookie；无登录态的链接可能抓不到。
- **不支持迅雷 P2SP 私有协议**（需接入迅雷 CDN，第三方无法实现）。
- **BT 做种**会持续占用上传带宽，可在设置中关闭。
- **架构**：打包后的 `.app` 面向 Apple Silicon（arm64）；Intel Mac 需在对应架构上重新打包。

## 免责声明

本工具仅供个人学习与技术交流使用。请遵守相关网站的服务条款与所在地区的法律法规，仅下载你有权获取的内容，尊重创作者版权。作者不对因使用本工具产生的任何法律纠纷或损失承担责任。
