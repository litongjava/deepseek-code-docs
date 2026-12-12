# 桌面版在 Android 上运行的原理与命令

DeepSeek Code 通过共享界面和引擎，把桌面版的开发工作流带到 Android。构建系统将 React 界面打包进 APK，将 Rust 引擎编译为 Android 原生库；Android WebView 显示界面，应用内 Bridge 提供与桌面版一致的接口。手机本机即可完成会话管理、工具审批、文件操作和命令执行。

## 从桌面工作台到手机应用

请求按下面的顺序流转：

```text
Android WebView 中的 React 界面
  → 手机回环地址上的 Bridge
    → 共享 Rust 引擎、会话、权限与持久化
      → 模型服务 / 文件工具 / Bash 工具
                                → PRoot → Ubuntu 用户空间
```

Tauri 提供应用容器和平台接口，共享前端便于保留熟悉的聊天与项目操作。移动入口在应用私有数据目录初始化全局目录库 `global.db` 和 `data/sessions/`，各会话使用独立的 `session.db`，并在应用进程内启动 Bridge，前端取得实际端口和本进程的访问密钥后连接。Bridge 从 30085 端口尝试监听，端口占用时可以选择后续端口，因此调用方通过应用接口发现端点。

引擎在 Android 原生库中运行；Ubuntu 用于补齐 Bash、包管理器和开发工具。手机与桌面各自使用本地数据目录，共享代码和数据格式不会自动同步两个设备的历史。

## PRoot 如何提供 Linux 工具

Android 与常见 Linux 发行版共享内核基础，但应用环境和用户空间工具不同。应用随 APK 打包 PRoot 及其运行组件，首次启动下载并校验与 CPU 架构匹配的 Ubuntu 根文件系统，放入应用私有数据中。

PRoot 在用户空间处理进程的路径和相关系统调用，使 Bash、APT、Git、Python、Node.js 等程序使用 Ubuntu 的文件系统与软件库。它使用手机现有内核，无需 Root 或启动完整虚拟机；程序仍受 Android 应用权限约束。

只有 `aarch64` 和 `x86_64` 有对应的基础镜像。下载通过 SHA-256 校验后，安装程序解包、复制硬链接的目标、跳过设备文件，完成基础配置后写入 `.deepseek-ready`。启用环境还要找到 PRoot 和根文件系统中的 `bin/bash`。未就绪时，自动选择的终端使用系统 Shell。

## 应用实际怎样启动命令

引擎设置 `DEEPSEEK_CODE_PROOT`、`DEEPSEEK_CODE_PROOT_LOADER` 和 `DEEPSEEK_CODE_ROOTFS`，定位 APK 中的 PRoot、loader 和已安装的根文件系统。原生可执行组件以 `lib*.so` 形式打包并提取到应用的原生库目录，配合 Android 的执行规则。

模型工具使用外部 `bash` 或 `sh`、环境已就绪且不走单独的沙箱包装时，命令按以下结构启动。内置 `brush` 走另一条执行路径，不会因为安装了 Ubuntu 就变成 `/bin/bash`。以下是原理示意，路径由应用自动提供：

```text
libproot.so -0 --link2symlink --kill-on-exit \
  -r <Ubuntu 根目录> \
  -b <应用数据目录> -b <工作区目录> \
  /bin/bash -c '<命令>'
```

- `-0` 在 Ubuntu 用户空间模拟 root 身份，便于 APT 安装软件。
- `--link2symlink` 适配硬链接行为，`--kill-on-exit` 配合进程退出清理。
- `-r` 选择 Ubuntu 根文件系统，`-b` 将工作区等宿主目录按原路径绑定进去。存在时还会绑定 `/dev`、`/proc`、`/sys`、`/storage` 和 `/sdcard`，不会增加 Android 存储权限。

启动时还会配置 `PROOT_LOADER`、`LD_LIBRARY_PATH`、`PROOT_TMP_DIR`、Ubuntu 的 `PATH`、`HOME` 和 UTF-8 语言环境。应用文件工具与 Bash 因此可处理同一工作区；交互终端复用相同环境，并通过 PTY 启动登录 Bash。

## 在电脑构建并安装 Android 应用

按[构建与安装](./build.md)准备原生组件、选择真机或模拟器目标并安装 APK。只编译 Rust 库不会生成可安装的应用，也不会准备 PRoot。

## 在手机应用内运行开发命令

按[打开 Ubuntu 终端](./usage.md#打开-ubuntu-终端)检查系统和工作区，再[安装开发工具](./usage.md#安装开发工具)并试运行 Python 和 Node.js。下载镜像、软件和访问远程模型需要网络，不会因此把本机命令转移到服务器。

## 使用电脑的项目和工具

按[连接服务器](./usage.md#连接服务器)切换执行端。此时界面仍在手机，引擎、命令和文件读写运行在电脑上，不使用手机的 Ubuntu 环境。切回**在本机运行**即可继续手机上的会话。
