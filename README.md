# Chengyin 澄音

HyperOS 全局音效增强。基于 LSPosed，接管系统「音质音效」，并在设置首页加一张澄音卡片。

作者：阳光（QQ 2484335691）

## 功能
- 全局调音、3D 环绕、空间细节、人声前置、宽声场、响度补偿
- 五段均衡器
- 系统「音质音效」入口直接打开澄音
- 设置首页的澄音卡片和设备卡片

## 环境要求
- Root（KernelSU / Magisk / APatch）
- LSPosed
- HyperOS 系统自带「音质音效」（com.miui.misound）

## 安装
1. 在 Releases 下载 `Chengyin-module-vX.zip`（澄音模块），刷入后重启
2. 打开 LSPosed，启用 Chengyin，作用域勾选：设置、系统界面、音质音效
3. 再重启一次

也可以只装 `Chengyin-x.y.z.apk` 来更新 App。

## 说明
- 只用公开的 AudioEffect 会话接口，不修改 audio_effects.xml，也不动 HAL，卸载即恢复
- 本项目暂不公开源码
- 已在 Redmi Turbo 4（HyperOS 3 / Android 16）上开发，其他机型未测试

© 2026 阳光. All rights reserved.
