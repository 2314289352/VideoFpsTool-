# VideoFpsTool / 视频帧率转换器 v1.1

轻量、零依赖的 Windows 视频帧率批量转换工具（基于 FFmpeg + .NET Framework 4.8 WPF），单文件仅 **117.5 KB**，双击即用。  
Lightweight, zero-dependency Windows GUI for batch changing video frame rates with FFmpeg — single **117.5 KB** executable.

## v1.1 更新

- **体积大幅压缩**：`164 KB` → **`117.5 KB`**（较 v1.0 的 `164 KB` 再减 `46.5 KB`）。构建时自动压缩内嵌 XAML 样式资源，无运行时依赖、无加壳。
- **深 / 浅双主题与墨点切换**：默认深色，可在「设置 → 高级设置」中切换浅色或旋转强调色相角 H；切换保存后播放整窗 8 圆墨点平滑扩散过渡。
- **自绘标题栏（`WindowChrome`）**：标题栏融入主题并随墨点同步切换，保留拖动、双击最大化、贴边分屏与系统右键菜单。
- **动效与交互优化**：去除按钮缩放回弹与弹入抖动，统一柔和缓动；修复高级参数展开抽搐与连点卡顿，配置保存改为防抖写入。

<img width="1350" height="902" alt="界面预览" src="https://github.com/user-attachments/assets/0e758d16-b53c-4d8f-8f71-70d46532de88" />

## 核心功能

- **目标帧率与预设**：支持自定义输入与快捷胶囊（`12 / 15 / 24 / 25 / 30 / 60`），左侧徽标实时联动。
- **批量队列与拖拽**：整窗拖入或多选视频、运行中追加任务，右键支持移除 / 清空 / 重试失败项 / 打开输出目录。
- **高级参数（默认折叠）**：编码器（`libx264` / `libx265` / `h264_nvenc`）、`Preset`、`CRF / CQ`、线程数、并行数（`1–8`）、音轨模式（拷贝 / 移除）、输出目录。
- **实时命令预览与安全控制**：单行预览并一键复制等效 FFmpeg 命令；支持「仅完成当前」与「终止任务」，失败或终止仅清理半截输出。
- **兼容与保护**：自动探测并缓存 FFmpeg，`FFmpeg < 5.1` 自动回退 `-vsync cfr`；目标目录不可写时自动回退至桌面 / 文档 / 程序目录。
- **折叠日志**：默认折叠，支持复制、清空、保存 txt。

## 运行要求

- Windows 10 / 11（内置 `.NET Framework 4.8`）
- 本机已安装 `ffmpeg.exe`（位于 `PATH`、程序同目录，或在「设置」中手动选择）

## 快速开始

1. 运行 `视频帧率转换器.exe`。
2. 拖入视频或点击「添加文件」。
3. 选择目标帧率（默认 `12 fps`），按需展开「高级参数」。
4. 点击「开始转换」，默认输出至原目录 `{name}_{fps}fps.ext`（重名自动追加 `_1` / `_2`）。

## 默认等效命令

```bash
ffmpeg -hide_banner -y -i input.mp4 -vf fps=12 -fps_mode cfr -c:v libx264 -preset slow -crf 18 -c:a copy input_12fps.mp4
```

## 编码器与配置

- `libx264`（默认，兼容性最佳）｜`libx265`（体积更小，编码较慢）｜`h264_nvenc`（N 卡硬件加速）
- 配置路径：`%APPDATA%\VideoFpsTool\config.json`（不可写时回退至程序目录 `config\config.json`）

## 支持格式

`.mp4` `.mov` `.mkv` `.avi` `.flv` `.wmv` `.webm` `.m4v` `.ts` `.mts` `.m2ts` `.mpg` `.mpeg` `.3gp` `.ogv` `.vob` `.rmvb`

## 从源码编译

无需 Visual Studio，运行自带 `csc.exe` 即可：

```bat
build.bat
```

输出：`dist\视频帧率转换器.exe`（构建脚本会自动将 `ThemePalette.cs` 内 XAML 压缩为嵌入资源，直接用 `csc` 不带 `/define:EMBED_STYLES` 亦可编译）。

## License

MIT
