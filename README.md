# 抖音液态玻璃助手（LiquidGlassHelper 抖音改造版）

在直板 iPhone 上用**数据层配置开关**给官方抖音（`com.ss.iphone.ugc.Aweme`）尝试开启液态玻璃底栏：不注入、不改包抖音，只改写抖音沙盒里的实验/灰度配置，需要手机上已安装官方抖音。

## 改了什么（相对上游 mj6495204-del/LiquidGlassHelper-Douyin v1.0.7）

- 依据 TikTok 48.3.0 已验证结构，把 `ttk_tabbar_liquid_glass_config` 子字典里的两个布尔键 `ttk_tabbar_liquid_glass_enabled`、`ttk_tabbar_non_fullscreen_liquid_glass_enabled` 置为开/关（原 fork 只在顶层写猜测键）。
- 保留原顶层猜测键作为兜底，同时兼容 `awe_*` / `aweme_*` 别名。
- 同一 SQLite 连接里改固定行 + 扫描到的疑似实验行，开启前备份原值、锁定触发器，关闭时还原。
- 同步改写 `Documents/infra-filestorage/ab_chunk/regular` 下含玻璃配置的 `.chunk` 缓存并更新 `__metadata` 的 `sizes`。
- 版本号 1.0.8，显示名「抖音液态玻璃助手」。

## 构建

GitHub Actions（macos-latest）自动拉取上游固定提交、打上 `overlay.patch`、xcodegen + xcodebuild 编译未签名 IPA，发布到 Release：`v1.0.8` 资产 `DouyinLiquidGlassHelper-1.0.8.ipa`。

## 说明

- 真机是否生效未验证；这是数据层开关路线，若抖音服务端下发的实验结构不同可能无效，在助手内关闭即可恢复。
- 依赖 iOS 沙盒逃逸漏洞（与上游一致，iOS 26.0–27.3 直板机），风险自负，仅用于技术研究。
- 上游代码 GPL-3.0，本仓库补丁同样 GPL-3.0。
