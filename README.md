# 青龙客户端 iOS 27 液体玻璃构建

基于 LinxiDev/qinglong-app v4.1.0，应用
`liquid-glass-compat.patch` 后在 GitHub Actions
（macos-latest + 最新 Xcode）构建未签名 IPA。

改动：iOS 原生液体玻璃底部导航（UIGlassEffect）、
UIScene 生命周期、青龙新旧接口双向兼容
（2.16.5 旧面板与新版 detail 接口都保留）、
包内版本号修正为 4.1.0。

推送到 main 或手动运行 workflow 即构建，
产物在 Actions 的 Artifacts 里下载，
再用自己的方式签名安装。
