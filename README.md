# 青龙客户端（液体玻璃二改版）

**基于 [青龙面板](https://github.com/whyour/qinglong) 打造的第三方 iOS 客户端 · iOS 液体玻璃适配**

> 本项目为**二次修改版**，基于原项目 [LinxiDev/qinglong-app](https://github.com/LinxiDev/qinglong-app)（作者：林夕）v4.1.0 修改。
> 原项目地址：https://github.com/LinxiDev/qinglong-app
> 二改作者：**i2stay**

![Flutter](https://img.shields.io/badge/Flutter-3.50.0-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.14-0175C2?logo=dart&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-iOS-lightgrey)
![License](https://img.shields.io/badge/License-AGPL--3.0-blue)
![Release](https://img.shields.io/github/v/release/i2stay/qinglong?label=release&color=orange)

功能特性 · 二改内容 · 界面预览 · 系统要求 · 下载安装 · 自行构建 · 常见问题

---

## 项目简介

青龙客户端是基于青龙面板的第三方客户端，使用 **Flutter** 构建。本仓库是其 iOS 液体玻璃二改版，在原版基础上适配新版 iOS 的液体玻璃设计，并修复新旧面板接口兼容等问题。

- 原作者：**林夕**（[LinxiDev/qinglong-app](https://github.com/LinxiDev/qinglong-app)）
- 二改作者：**i2stay**
- 面板兼容：旧版面板（如 v2.16.5）与新版面板（detail 接口）双向兼容
- 支持多账号、多面板切换，深色模式全量适配

## 二改内容

| 模块 | 说明 |
| --- | --- |
| 🫧 液体玻璃 | 原生系统 TabBar（悬浮玻璃条 + 可拖动透镜）、顶部左右玻璃按钮、日志页玻璃按钮 |
| 🔀 接口兼容 | 新旧接口双向保留：新版面板走 `detail` 接口，旧版面板走原接口，404/410 自动回退 |
| ⏰ 定时任务 | 平铺列表、一页拉全部任务懒渲染、置顶红色图钉标记、筛选标签/更多操作按钮可在系统设置开关 |
| 📄 脚本查看 | 多级路径脚本可点进查看，代码配色对齐旧版 3024-night 主题 |
| 🧾 日志历史 | 按面板日志名称搜索，多级路径任务也能搜到历史日志 |
| 👤 我的页面 | 按 LCSign 设置页风格重做：大圆角卡片 + 副标题，面板运维入口保留 |
| 🔁 双击切号 | 双击顶部标题切换账号，与原版一致 |
| 🆕 版本检测 | 基于本仓库 GitHub Releases 的更新提示 |

## 功能特性（原版）

| 模块 | 说明 |
| --- | --- |
| 🔐 多账号 / 多面板 | 同时管理多个青龙面板，一键切换身份，长按删除、拖拽排序 |
| ⏰ 定时任务 | 任务列表（置顶 / 状态 / 筛选）、任务详情、日志查看、批量启停与运行 |
| 🔑 环境变量 | 变量增删改查、置顶排序、启用禁用、批量操作 |
| 📄 配置文件 | 查看与编辑，支持新增配置 |
| 📜 脚本管理 | 树形文件浏览、脚本编辑、历史版本对比与恢复 |
| 📦 订阅与依赖 | 订阅管理，依赖安装 / 卸载 / 重装 |
| 🧾 日志中心 | 任务日志、登录日志、通知日志一站式查看 |
| 📊 运行概览 | Dashboard 面板状态与运行数据一目了然 |
| 🔔 通知设置 | 支持 Bark / Telegram / 钉钉 / 飞书 / 企业微信 / PushPlus 等主流渠道 |
| ☁️ iCloud 备份 | iOS 端配置与环境变量云备份 |
| 🌙 深色模式 | 全量适配，跟随系统或手动切换 |

## 界面预览

<!-- 截图待补充：把图片放到 screenshots/ 目录后取消下面注释并改文件名
| 定时任务 | 我的页面 | 配置文件 | 关于软件 |
| --- | --- | --- | --- |
| ![定时任务](screenshots/tasks.png) | ![我的页面](screenshots/mine.png) | ![配置文件](screenshots/config.png) | ![关于软件](screenshots/about.png) |
-->

正式版 v1.0.22 已发布，见 Releases 下载。

## 系统要求

| 平台 | 最低要求 | 说明 |
| --- | --- | --- |
| iOS | 15.0 及以上 | 液体玻璃效果需新版 iOS；未签名 IPA 需自签安装 |
| Flutter | 3.50.0 | Dart SDK ^3.14.0（自行构建时） |
| 原版青龙客户端 | [ayoulx/qinglong-app](https://github.com/ayoulx/qinglong-app) |
| LCSign（签名工具，液体玻璃参照） | [sign.lc](https://www.sign.lc/) |
| 青龙面板 | v2.16.5 及以上 | 新旧接口自动兼容；运行概览/数据清理/IP 黑名单等需 v2.22+ |

## 下载安装

前往 [Releases](https://github.com/i2stay/qinglong/releases) 下载最新版：

| 文件 | 平台 | 安装方式 |
| --- | --- | --- |
| `qinglong-x.y.z-unsigned.ipa` | iOS | 未签名，需自签（LCSign / TrollStore / AltStore / Xcode）后安装 |

## 自行构建

本仓库不存放完整源码，只存放二改补丁；构建时拉取原项目 v4.1.0 源码并应用补丁：

```bash
# 1. 克隆本仓库与原项目
git clone https://github.com/i2stay/qinglong.git
git clone --depth 1 --branch v4.1.0 https://github.com/LinxiDev/qinglong-app.git app

# 2. 应用二改补丁
cd app
git apply ../qinglong/liquid-glass-compat.patch

# 3. 安装依赖并构建（需 macOS + Xcode）
flutter pub get
cd ios && pod install && cd ..
flutter build ios --release --no-codesign
```

GitHub Actions 已配置自动构建：推送到 `main` 分支后自动构建未签名 IPA 并发布到 Releases。

## 项目结构

```
qinglong/
├── README.md                    # 本说明
├── liquid-glass-compat.patch    # 二改补丁（基于原项目 v4.1.0）
└── .github/workflows/
    └── build-ios.yml            # CI：拉原源码 → 应用补丁 → 构建 IPA → 发布 Release
```

## 常见问题

- **IPA 怎么安装？** 产物未签名，用 LCSign 等签名工具签名后安装。
- **旧版面板能用吗？** 能。配置文件、脚本、日志的新旧接口都保留，自动回退，v2.16.5 实测可用。
- **液体玻璃没效果？** 需新版 iOS 系统；旧系统自动降级为普通材质。
- **多账号有上限吗？** 普通用户 5 个，VIP 不限（原版规则）。

## 相关链接

| 资源 | 地址 |
| --- | --- |
| 原项目（二改来源） | [LinxiDev/qinglong-app](https://github.com/LinxiDev/qinglong-app) |
| 原版青龙客户端 | [ayoulx/qinglong-app](https://github.com/ayoulx/qinglong-app) |
| LCSign（签名工具，液体玻璃参照） | [sign.lc](https://www.sign.lc/) |
| 青龙面板 | [whyour/qinglong](https://github.com/whyour/qinglong) |
| 版本下载 | [GitHub Releases](https://github.com/i2stay/qinglong/releases) |
| 问题反馈 | [GitHub Issues](https://github.com/i2stay/qinglong/issues) |

## 免责声明

本项目为青龙面板的第三方客户端，与青龙官方无关；为原项目 [LinxiDev/qinglong-app](https://github.com/LinxiDev/qinglong-app) 的二次修改版。请合理使用脚本功能，遵守目标站点的服务条款。

## 许可证

本项目基于 [GNU AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) 协议开源，与原项目一致。

如果这个项目对你有帮助，欢迎点一个 ⭐ Star 支持一下
