# 世界时钟 (WorldClock-Win32)

Windows 桌面版世界时钟：通过 NTP 授时服务器校准本机时间，并同时显示多个城市的当前时间与日期，每秒刷新。

纯 C + Win32 API 实现，**不依赖任何运行库**（无 MSVCRT / UCRT），单文件 exe 约 136 KB，支持 x86 与 x64 两种目标。

![主界面](screenshot-main.png)

## 功能

- 本机时间大字显示，附时区名称与日期（含星期）
- NTP 网络校时：内置国内外多个授时服务器（nist / nict / ntsc / aliyun / cloudflare / google / apple 及各大洲 pool 节点），支持「自动（依次尝试常用服务器）」和手动指定
- 显示校时结果：命中服务器、设备时钟偏差（ms）、网络延迟（ms）、更新时间，默认每 10 分钟自动刷新
- 城市列表：北京、东京、首尔、新加坡、曼谷、新德里、迪拜、莫斯科、伊斯坦布尔等，按 UTC 偏移正确换算，包含 +5:30、+3 等非整小时时区
- 断网时自动回退到本机时间，不会卡死界面

![手动同步](screenshot-sync.png)

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `main.c` | 程序主体：窗口、绘制、NTP 线程、城市列表与滚动 |
| `core.h` | 与平台无关的核心逻辑：64 位除法、NTP 报文解析 |
| `win.h` | Win32 API 的声明与调用绑定（不使用任何 SDK 头文件） |
| `gen_defs.py` | 生成 kernel32 / user32 / gdi32 / ws2_32 等导入库的 .def 文件 |
| `build.sh` | 构建脚本（clang + lld-link + llvm-dlltool + llvm-rc） |
| `app.rc` / `app.ico` / `app.manifest` | 图标、资源、清单（嵌入 DPI 感知与主题） |
| `test_core.c` | core.h 的单元测试 |

## 构建

需要 clang、lld-link、llvm-dlltool、llvm-rc（Windows 上可用 LLVM 官方发行版，Linux/macOS 可用 `brew install llvm` 或 `apt install clang lld llvm`）。

```bash
./build.sh x86    # 生成 build/x86/WorldClock.exe
./build.sh x64    # 生成 build/x64/WorldClock.exe
```

## 运行

Windows 7 及以上直接双击 `世界时钟2026.12.12-4版本.exe` 即可（也可以在 [Releases](../../releases) 里下载）。

Linux 上可以用 Wine 运行（需要图形环境）：

```bash
WINEPREFIX=~/.wine-clock wine 世界时钟2026.12.12-4版本.exe
```

> 注：如果内核不支持 32 位 futex（部分容器/虚拟化环境），32 位 Wine 前缀会启动失败，此时可用 Wine 的 WoW64 模式（64 位进程承载 32 位 PE）运行。

## 三平台汇总

Windows / Linux / iOS 三个版本与下载入口：<https://hanyeguguang.github.io>

## 许可证

本项目基于 [MIT License](LICENSE) 开源，Copyright (c) 2026 寒夜孤光 (HanYeGuGuang)。