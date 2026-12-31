> [!IMPORTANT]
> **仓库已迁移**：由于原账号访问问题，本项目已永久迁移至新仓库 **[ZhiyanYe/NarutoOS2](https://github.com/ZhiyanYe/NarutoOS2)**。
> 后续所有版本更新、安装包下载与问题反馈请前往新仓库：https://github.com/ZhiyanYe/NarutoOS2

<div align="center">

<img src="assets/AppIcon.png" width="128" height="128" alt="Naruto OS 2">

# Naruto OS 2

专为 Apple Silicon Mac 优化的《火影忍者 Online》第三方原生桌面客户端

[![Platform](https://img.shields.io/badge/macOS-14.0%2B%20(Apple%20Silicon)-1e6b4a)](#安装说明)
[![Release](https://img.shields.io/github/v/release/qiuyuehu/NarutoOS2?include_prereleases&color=1e6b4a)](https://github.com/qiuyuehu/NarutoOS2/releases)

</div>

---

## 简介

**Naruto OS 2** 是一款由个人独立维护的免费 macOS 第三方桌面客户端，基于开源 Flash 播放器内核 **Ruffle**，针对 Apple Silicon（M 系列芯片）与 Metal 图形接口做了深度原生适配，提供独立登录档案管理、高帧率流畅渲染与轻量化桌面体验。

> 本软件免费提供使用，与游戏官方无任何隶属、合作或授权关系。目前处于公开 Beta 测试阶段，仅提供 Apple Silicon（arm64）版本。

---

## 安装说明

1. 前往 [Releases 页面](https://github.com/qiuyuehu/NarutoOS2/releases) 下载最新版的 `Naruto-OS-2-*.dmg`。
2. 双击打开 DMG，将 **Naruto OS 2** 拖入 `应用程序（Applications）` 文件夹。
3. **首次打开放行说明**：由于本软件尚未购买 Apple Developer ID 商业签名与公证，macOS 首次启动时可能会提示「无法验证开发者」或「已损坏」：
   - 打开「系统设置 → 隐私与安全性」，在底部找到关于 `Naruto OS 2` 的提示并点击 **「仍要打开」**；
   - 若系统提示「已损坏，无法打开」，可在终端执行以下命令移除下载隔离属性后重新打开：
     ```bash
     xattr -cr "/Applications/Naruto OS 2.app"
     ```

---

## 使用指南

游戏窗口右上角点击 **「更多（···）」** 即可随时调整 **Flash 画质**、**前台帧率** 与 **渲染缩放**。不同场景的推荐配置如下：

| 使用场景 | 推荐配置 | 说明 |
| --- | --- | --- |
| **日常单开（推荐）** | Flash 画质 **高** + 渲染缩放 **1× / 2×** | 画面清晰锐利，兼顾流畅度与系统资源占用 |
| **多开挂机 / 省电** | Flash 画质 **低** + 渲染缩放 **1×** | 显著降低显存与功耗占用，适合长时间后台或低负载运行 |
| **高分辨率超清体验** | Flash 画质 **高** + 渲染缩放 **3× / 4×** | 画面最细腻，但显存与 GPU 负载更高，建议高配机型尝鲜 |

**实用小贴士：**
- **清理缓存**：若登录页或游戏资源偶发异常，可在「设置 → 缓存」或游戏菜单中执行「仅清缓存」，无需重新输入账号密码。
- **检查更新**：在「设置 → 关于」中点击「检查更新」，即可获取最新 Beta 或正式版本。

---

## 支持作者

Naruto OS 2 免费提供使用。如果这个项目对你有所帮助，欢迎自愿支持作者继续维护。

> 打赏属于完全自愿的无偿赠与，不影响任何使用权限，不附带任何专属功能、服务或其他权益，请量力而行。

<div align="center">
  <img src="assets/SupportQR.png" width="240" alt="微信赞赏码 · 攸也">
</div>

---

## 使用声明与开源许可

Naruto OS 2 是由个人独立维护的免费第三方 macOS 桌面客户端，用于访问和运行《火影忍者 Online》官方网页端。本项目与游戏开发商、发行商、运营商及相关知识产权权利人不存在隶属、代理、合作或官方授权关系。

### 软件与版权
- 本软件不提供独立游戏服务器，不修改游戏服务端逻辑，不内置任何外挂、修改器或第三方插件。
- 不提供账号交易、代练、充值代理或解锁码销售服务。
- 《火影忍者》《火影忍者 Online》及相关名称、商标、美术、音视频及游戏内容归相应权利人所有。

本软件使用了以下开源组件及其相关依赖：

| 组件 | 用途 | 许可证 |
| --- | --- | --- |
| [Ruffle](https://github.com/ruffle-rs/ruffle) | Flash 内容解析与运行 | MIT / Apache-2.0 |
| [mimalloc](https://github.com/microsoft/mimalloc) | 内存分配与管理 | MIT |

启动器及原生宿主程序采用闭源方式免费分发供个人使用，完整第三方版权与许可文本随应用包附带（可在应用内「关于 → 使用协议与许可」查看）。各开源组件继续适用其原有许可证。

未经许可，禁止对作者享有权利的闭源部分进行商业销售、二次倒卖、篡改重打包或冒名分发。

### 隐私与账号安全
- 登录通过游戏官方服务完成，登录会话由 macOS WebKit 与系统钥匙串（Keychain）保存在本机，档案、缓存及运行日志均存储在本地。
- 本软件不设由作者运营的用户数据后台，不主动向作者上传账号密码、登录凭据、聊天内容、游戏数据或运行日志。
- 仅在您主动点击「检查更新」或访问项目主页时连接 GitHub 公开接口。

### 使用风险
**本软件为非官方第三方客户端，使用时存在兼容性异常、登录受限、账号冻结或封禁等风险。** 请在使用前阅读并遵守[《腾讯游戏许可及服务协议》](https://game.qq.com/contract.shtml)及游戏官方相关规定；如相关规则禁止使用，请勿使用。作者无法保证游戏官方持续允许或兼容本软件，也无权解除账号处罚或恢复游戏数据。完整条款请参阅客户端首次启动时的《使用协议与免责声明》。

### 反馈与联系
如遇问题或有改进建议，欢迎前往 [Issues](https://github.com/qiuyuehu/NarutoOS2/issues) 反馈（提交日志或截图前请先遮挡账号等个人敏感信息）。
