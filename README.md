# VideoFpsTool / 视频帧率转换器

> A lightweight, zero-dependency Windows GUI tool for batch changing video frame rates with FFmpeg — built as a single **164 KB** executable.  
> 一款轻量、零依赖的 Windows 图形化视频帧率批量转换工具.exe（基于 FFmpeg），单文件仅 **164 KB**，双击即用。

<img width="1350" height="902" alt="界面预览" src="https://github.com/user-attachments/assets/0e758d16-b53c-4d8f-8f71-70d46532de88" />

---

## GitHub About（仓库简介推荐）

- **English**: `A lightweight, single-file (164 KB) Windows GUI for batch changing video frame rates with FFmpeg. Zero dependencies, drag & drop, customizable presets.`
- **中文**: `轻量级单文件（164 KB）Windows 视频帧率批量转换工具，基于 FFmpeg，零依赖双击即用，支持拖拽队列与自定义编码预设。`
- **Suggested Topics**: `ffmpeg` `video-converter` `fps` `wpf` `csharp` `windows` `batch-processing` `desktop-app`

---

## Features / 核心功能

| Feature | 功能说明 |
|---|---|
| **Single-file, Zero Dependencies** (`164 KB`) | **单文件零依赖**（`164 KB`）：基于 Windows 10/11 自带的 `.NET Framework 4.8 + WPF`，无需安装 Python 或任何运行库。 |
| **Target FPS & Quick Presets** | **目标帧率与预设**：支持自定义数值输入及快捷胶囊（`12 / 15 / 24 / 25 / 30 / 60`），左侧胶片徽标实时联动。 |
| **Batch Queue & Drag-and-Drop** | **批量队列与拖拽**：支持多选与整窗拖入视频、运行中追加任务，右键可移除、清空、重试失败项、打开输出目录。 |
| **Advanced Encoding Options** | **高级参数（默认折叠）**：内置选项通俗说明与「恢复默认值」按钮，可调编码器（`libx264` / `libx265` / `h264_nvenc`）、`Preset`、`CRF / CQ`、线程数、并行任务数（`1–8`）、音轨模式（拷贝 / 移除）及输出目录。 |
| **Live Command Preview** | **实时命令预览**：底部单行展示真实可执行的 FFmpeg 命令，支持悬停查看与一键复制。 |
| **Safe Task Control** | **安全任务控制**：运行中提供「仅完成当前」与「终止任务」，终止或失败时仅清理对应任务的半截输出文件。 |
| **FFmpeg Compatibility & Caching** | **兼容与缓存**：自动检测并按文件 `mtime/size` 缓存版本信息；`FFmpeg < 5.1` 自动将 `-fps_mode cfr` 回退为等价的 `-vsync cfr`。 |
| **Protected Folder Fallback** | **目录保护回退**：目标输出目录不可写时自动回退至桌面 / 文档 / 应用目录，并在日志中明确提示。 |
| **Collapsible Log & Theme Accent** | **日志与配色**：日志抽屉默认折叠（展开不挤压队列），支持复制、清空、保存为 txt；设置内支持强调色 H 色相旋转预览。 |

---

## Requirements / 运行要求

- **OS / 系统**：Windows 10 / 11（内置 `.NET Framework 4.8`）
- **FFmpeg**：Required on your system (`PATH`, same folder as `VideoFpsTool.exe`, or selected manually in **Settings**).  
  需要本机已安装 `ffmpeg.exe`（放在环境变量 `PATH`、与程序同目录，或在软件 **设置** 页中手动指定）。

---

## Quick Start / 使用方法

1. Download `VideoFpsTool.exe` from **Releases** and double-click to run.  
   从 GitHub **Releases** 下载 `VideoFpsTool.exe`，双击直接运行。
2. Drag & drop video files into the window, or click **添加文件 / 选择视频文件**.  
   将视频文件直接拖入窗口，或点击 **「添加文件」 / 「选择视频文件」**。
3. Pick a target frame rate (default `12 fps`). Click **高级参数** if you need custom encoder/preset/CRF/output settings.  
   选择目标帧率（默认 `12 fps`）；如需修改编码器、预设、画质或输出目录，展开右上角 **「高级参数」**。
4. Click **开始转换**. By default, output files are saved next to each source file as `{name}_{fps}fps.ext` (auto-numbered on conflict).  
   点击 **「开始转换」**，默认输出在原文件同目录，命名为 `{name}_{fps}fps.ext`（重名自动追加 `_1` / `_2`）。

---

## Default FFmpeg Command / 默认等效命令

```bash
ffmpeg -hide_banner -y -i input.mp4 -vf fps=12 -fps_mode cfr -c:v libx264 -preset slow -crf 18 -c:a copy input_12fps.mp4
```

> On `FFmpeg < 5.1`, `-fps_mode cfr` automatically falls back to `-vsync cfr`.  
> 当 `FFmpeg < 5.1` 时，`-fps_mode cfr` 会自动回退为等价的 `-vsync cfr`。

---

## Encoder & Preset Reference / 编码器与预设速查

| Encoder / 编码器 | Description / 说明 |
|---|---|
| `libx264` | Best compatibility across devices & players (Default). / 兼容性最好，几乎所有设备可直接播放（默认推荐）。 |
| `libx265` | Smaller file size at the same quality, slower encoding. / 同画质体积更小，但编码更慢，老设备可能不兼容。 |
| `h264_nvenc` | NVIDIA GPU hardware encoding, very fast, low CPU usage. / N 卡硬件加速，速度极快，同参数下体积略大。 |

- Software Presets (`libx264` / `libx265`): `ultrafast` → `veryslow` (faster/larger ↔ slower/smaller). Default: `slow`.  
  软件预设：`ultrafast` 最快体积最大，`veryslow` 最慢压缩率最高，默认推荐 `slow`。
- Hardware Presets (`h264_nvenc`): `default`, `p4`–`p7` (balanced → highest quality).  
  硬件预设：`default` 默认均衡，`p4`–`p7` 逐级偏向更高质量与压缩效率。

---

## Configuration / 配置文件

Saved automatically at `%APPDATA%\VideoFpsTool\config.json` (falls back to `config\config.json` next to the executable if unwritable).  
设置自动保存在 `%APPDATA%\VideoFpsTool\config.json`（无写权限时自动回退至程序目录 `config\config.json`）。

---

## Build from Source / 从源码编译

No Visual Studio or external SDK is required — uses the built-in .NET Framework 4.8 C# compiler (`csc.exe`):  
无需安装 Visual Studio 或额外 SDK，直接使用 Windows 自带 `csc.exe` 编译：

```bat
build.bat
```

Output / 编译输出：`dist\视频帧率转换器.exe`（rename to `VideoFpsTool.exe` before publishing if desired / 发布前可重命名为 `VideoFpsTool.exe`）。

---

## Supported Formats / 支持格式

`.mp4` `.mov` `.mkv` `.avi` `.flv` `.wmv` `.webm` `.m4v` `.ts` `.mts` `.m2ts` `.mpg` `.mpeg` `.3gp` `.ogv` `.vob` `.rmvb`

---

## License / 开源协议

MIT License
