# 安装客户端

本章面向使用应用的读者。已有可信的 Windows 安装包时，无需先安装 Node.js、Rust 或文档站。

## 安装前准备

准备与系统架构匹配的客户端安装包。Windows 桌面窗口需要 WebView2 Runtime。使用 Git 时安装 Git for Windows；默认的[模型命令 Shell](../configuration/preferences.md#shell-与-bash-路径)是内置 `brush`，不要求先装 Git Bash。

只有源码时看[从源码运行](./quick-start.md)，包括 [Linux 构建](./quick-start.md#linux-构建)和[制作安装包](./quick-start.md#构建-release-版本)。构建流程包含 Windows x64、Linux x64 和 macOS arm64，不代表每个平台都有可下载的安装包。

## 使用安装包

1. 从项目维护者提供的可信位置取得发布包，确认版本和系统架构。
2. 如果拿到 Windows 安装程序，按照该安装程序的实际提示安装。
3. 启动客户端。默认直接进入工作台，无需先选主题、运行模式或工作目录。

## 验收安装

Windows 客户端默认以最大化窗口启动，保留任务栏和窗口控制。可用右上角还原按钮或双击标题栏切回普通窗口；最大化不等于全屏。

窗口能打开，说明桌面运行环境基本就绪。准备好模型凭据或服务器账号，按[首次使用](./usage.md)检查模型、对话和会话切换。

窗口空白时检查 WebView2 和日志。窗口正常但聊天失败时，优先排查模型配置和网络，不必立即重新安装。

## 更新与卸载

更新前备份本地数据，再使用维护者提供的新版本。Desktop 默认不连接任何更新地址；检查更新会提示没有配置更新服务器。

自行部署更新服务时，启动 `dcd` 前设置环境变量 `DEEPSEEK_CODE_UPDATE_URL`，填**基础地址**，应用会追加 `/manifest.json`。下载只接受清单中给出的 `download_url`，清单还必须给出这个安装包的签名（`signature`），下载后用程序内置的公钥校验，不通过则删除。只想检查某份清单时，用[服务与团队](../configuration/services.md#插件、mcp-与诊断)中的**检查此更新源**，那里填完整地址。

卸载客户端与删除用户数据是两件事，不要假定卸载会清空数据。备份和迁移见[数据维护](../maintenance/data.md)。
