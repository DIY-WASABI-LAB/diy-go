# DIY-GO

> DIY-GO 安卓客户端 —— 配套 `dsh-phone-cast` 插件与模型装载器的 DSH 工作区客户端。

官网：https://jiemoai.work/diygo/

## 特性

- **原版完整 DeepSeek Harness 内置**：APK 内置原版完整 Harness 界面与 83 个 DSH 客户端插件 bundle；连接完成后直接进入完整 Harness，包括会话列表、工作区、聊天、思考/工具折叠、输入与停止、模型选择、图片/文件附件、插件页、设置页与自动化任务页。
- **多种连接方式**：本机优先连接 `dsh-phone-cast` 插件（`127.0.0.1:18780`），其次模型装载器 API Hub（`127.0.0.1:1237`）；也支持局域网、IPv6 直连与 5.0 P2P 房间（8 位字母+数字房间号 + Key）。同一台 PC 的插件可同时服务 Android 与 Windows 同步端，不会把另一方顶下线。
- **P2P 与电脑授权**：手机在「设置 → P2P 信令 → 管理电脑授权」输入电脑端显示的 8 位授权码，批准 PC 使用信令，最多授权 2 台电脑；同一房间内的已授权端点自动互联，不再做逐端配对、设备白名单或信任。
- **附件与下载落盘**：聊天图片/文件附件可从手机选择上传；完整 Harness 中的导出与下载（含 blob 与大文件）经信息通道取回后写入系统「下载」目录，大小与 SHA-256 与源一致。
- **安全与隐私**：不接入广告 SDK；信令仅接受 `wss://` 与本站域名；房间 Key / 直连密钥由 Android Keystore AES-GCM 加密落盘，日志与报错不含 Key（界面 Key 明文可见、可复制）。
- **系统要求**：Android 7.0（API 24）及以上。

## 范围

DIY-GO 当前定位为 DSH 工作区客户端：手机端 / Windows 同步端内置原版完整 Harness，并兼容模型装载器槽位 4 的 `dsh-screen` 转发端点；不提供其他 AI 平台的本地 UI，也不是通用聊天客户端。手机端不包含模型，也不包含电脑端插件；模型与工作区数据来自你的 DSH 与模型装载器。

## 下载

请前往本仓库 **Releases** 页面下载官方 APK：

- `DIY-GO-1.7.4-dev.apk`（versionName 1.7.4 / versionCode 22，开发签名，约 5.74 MiB）

配套组件：

- `dsh-phone-cast` 0.6.0：https://github.com/DIY-WASABI-LAB/dsh-phone-cast
- DIY-GO 同步端（Windows）1.3.6：https://github.com/DIY-WASABI-LAB/diy-go-sync
- 模型装载器：https://github.com/DIY-WASABI-LAB/diy-ai-loader

> 手机端软件为闭源专有软件，本仓库不提供源代码，仅提供官方说明与编译成品下载。禁止反编译、修改、再分发或商业利用，详见 [LICENSE.txt](LICENSE.txt)。

## 相关项目

- 模型装载器：https://github.com/DIY-WASABI-LAB/diy-ai-loader
- DIY-GO 同步端（Windows）：https://github.com/DIY-WASABI-LAB/diy-go-sync
- DIY-AI：https://github.com/DIY-WASABI-LAB/diy-ai

## 许可

专有软件，保留所有权利。详见 [LICENSE.txt](LICENSE.txt)。

