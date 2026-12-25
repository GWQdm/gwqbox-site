# GWQ 容器

GWQ 容器把系统镜像、容器运行时和远程桌面打包进一个纯色、干净的客户端：下载镜像，一键开容器，每个桌面独立窗口，鼠标键盘直接进容器。Windows、Linux、Android 三端同一套 Rust 核心。

- 官网：<https://gwqdm.github.io/gwqvm-site/gwqbox-site/>
- 作者：GWQ工作室
- 许可证：GPL-3.0-only

## 下载（1.1.1）

Windows 10/11 x64 安装版 Setup（当前用户安装，无需管理员权限；不提供免安装版）：

<https://aka.doubaocdn.com/s/0jlu2xNh7M>

SHA256：`30ab0b1d6f9caac2f9c960de2f497fcc950d7b5d6762103f787a23f2b5687371`

## 其他平台

Linux x86_64：

- deb：<https://aka.doubaocdn.com/s/gMVENxeJHR>
- tar.gz：<https://aka.doubaocdn.com/s/fv9aEUQCU6>

Android arm64 APK：

<https://aka.doubaocdn.com/s/Xwz3cQfaef>

所有平台都是安装包，不提供免安装压缩包。

## 功能

- 镜像库：内置 Ubuntu 24.04 桌面镜像，支持自定义 `.tar.zst` / `.tar.gz` 根文件系统地址。
- 多线程下载：分段并行下载，线程数与分段大小可调（1–64 线程、1–64 MB），实时显示进度、速度与剩余时间。
- 多容器多窗口：Windows / Linux 同时运行多个容器，每个桌面单独窗口；Android 为全屏桌面视图。
- 内置 VNC 与键鼠直通：鼠标、滚轮、键盘与 Ctrl / Shift / Alt / Esc / Win 组合键转发进容器，手机端有专用按键条。
- 自动检查更新：启动检查一次，之后每 30 分钟检查；设置与关于页可手动检查。发现新版本弹出更新窗，软件内多线程下载，支持「稍后」与「跳过此版本」。
- 纯色界面：浅色 / 深色 / 跟随系统，无渐变、无透明玻璃效果。

## 外部代理接口（可选，默认关闭）

本机 AI 或外部程序可通过 `agent.json` 启用本机接口，用于查看/启停容器和转发模型请求。默认 `enabled:false`、`token` 为空，仅监听 `127.0.0.1`，不会在应用界面显示。详见应用数据目录下的 `agent.json` 示例与字段说明。

## 更新清单

客户端默认读取官网目录下的 `version.json`：

<https://gwqdm.github.io/gwqvm-site/gwqbox-site/version.json>

## 版权

产品由 GWQ工作室制作。使用本软件产生的任何损失由使用者自行承担，GWQ工作室不承担任何责任，最终解释权归 GWQ工作室所有。
