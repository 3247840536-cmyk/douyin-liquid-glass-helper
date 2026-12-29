# 抖音液态玻璃（单用途助手 v2.0.0）

只做一件事：用数据层配置开关，尝试在直板 iPhone 上给官方抖音 **41.7.0**（`com.ss.iphone.ugc.Aweme`）开启官方透明底栏 / 液态玻璃效果。不注入、不改抖音 IPA、不塞进多应用合集；需要手机上已安装官方抖音 41.7.0。

## v2.0.0 改了什么

- 键改为抖音 41.7.0 `AwemeCore` 中真实存在的 `feed_transparent_bottom_bar_config`，四个子键：`transparent_tab_enable`、`transparent_inner_bottom_bar_enable`、`transparent_pinch_bottom_bar_enable`、`bottom_divider_enable`（开启时置 `false`）。
- 不再写入 TikTok 的 `ttk_tabbar_liquid_glass_config`，也不再写 30 多个顶层猜测键。
- 归档编解码移植自 GlassForSlabs / GlassAssistant 的 TikTokCodec：保留 `NSKeyedArchiver` 对象图，同时支持 `bplist00` 与 `ttzip 01 + zstd` 两种封装。
- 同步改写四条存储记录（settings / persistDataKey / groupData / persistDataKey.launcing）中可解析的归档，并同步 `com.aweme.TTKLibraCommonManager.groupData.chunk` 与 `__metadata.sizes`。
- 开启前逐行备份，写入后回读校验并锁触发器；关闭时恢复备份；异常自动回滚。
- UI 只保留抖音一个开关，显示诊断信息（编码、字节数、是否含配置组、各子键状态）。

## 构建

GitHub Actions `macos-15-intel`：上游固定提交 → 应用 v2 补丁 → 拉取 GlassForSlabs zstd 源码 → xcodegen + xcodebuild → Release `v2.0.0` 资产 `DouyinLiquidGlass-2.0.0.ipa`。

## 说明

- 数据层强开方案，不是改包/注入/自绘；真机是否生效取决于抖音 41.7.0 是否读取该配置，未能在真实设备验证。
- 未签名，用全能签自签安装；依赖 iOS 沙盒逃逸漏洞（与上游一致）。
- 上游代码 GPL-3.0，本仓库补丁同样 GPL-3.0。
