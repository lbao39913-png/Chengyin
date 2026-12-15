# Chengyin 澄音

> 为 HyperOS 打造的全局音效增强。一个模块，接管系统「音质音效」，在设置首页加上澄音卡片，十段均衡、3D 环绕、空间音效一次到位。

作者：阳光（原创代码，QQ 2484335691）｜UI 参考：酷安 @老颜吖

当前版本：**0.9.47**（新增：自定义卡片头像与名称、新版本提示）

<p align="center"><img src="https://raw.githubusercontent.com/lbao39913-png/Chengyin/main/images/main.png" width="360" alt="澄音实机截图"></p>

![澄音功能](https://raw.githubusercontent.com/lbao39913-png/Chengyin/main/images/preview-2.png)

---

## 简介

澄音（Chengyin）是一款面向小米 / Redmi / POCO 机型的 Root 音效模块。它以 LSPosed 模块的形式工作：

- 点开系统自带的「音质音效」入口，会直接进入澄音界面
- 设置首页多出两张卡片：一张显示澄音当前状态，一张显示本机信息
- 所有效果作用于全局音频输出，音乐、视频、游戏、通话外的系统声音都能生效

澄音只使用 Android 公开的 AudioEffect 接口（均衡器、低频增强、虚拟环绕、响度增强），**不修改 audio_effects.xml，不动 HAL，不替换系统文件**。卸载模块后，系统声音即恢复原样。

---

## 功能一览

### 🎧 澄音主页
- 顶部线条波形显示开关状态，点一下即可开 / 关澄音
- **十段均衡器**（31 Hz – 16 kHz，±12 dB）：拖动节点调整曲线，双击单段归零
- 内置预设：原声、自然、低频、人声、空间、影院、游戏、摇滚、古典、外放增强等，也可「存为我的」
- 界面跟随系统深色 / 浅色模式

### ✨ 音效
- **3D 环绕**、**空气感**、**人声前置**、**宽声场**、**人声清晰**、**响度补偿**，六项一键开关
- 右上角面板：**声道平衡**、**防破音**

### 🎛️ 控制中心磁贴
- 单击开关澄音，长按弹出场景面板：原声 / 听歌 / 视频 / 游戏

### ⚙️ 设置首页卡片
- **澄音卡片**：显示当前预设和开启状态，带线条波形，点击直接打开澄音；头像和名称可自定义（见下方「自定义卡片」）
- **本机信息卡片**：机型、系统版本、运行内存、存储空间，搭配锁屏壁纸缩略图，点击进入「我的设备」

### 🎨 自定义卡片
在澄音右上角面板 →「设置首页卡片」里调整：
- **卡片头像**：8 款内置图案（苹果 黑 / 白 / 银、澄音、声波、耳机、音符、圆点），也可以从相册选一张，随时恢复默认
- **卡片名称**：自定义卡片标题，最多 16 个字，附带常用名称快捷选择，可恢复默认「Chengyin」
- **更新提示**：打开澄音时自动检查 GitHub 上的新版本；有新版本时，设置首页卡片会显示红色「有新版本」

![内置头像图案](https://raw.githubusercontent.com/lbao39913-png/Chengyin/main/images/avatar-presets.png)

![卡片头像](https://raw.githubusercontent.com/lbao39913-png/Chengyin/main/images/preview-custom-1.png)

![卡片名称](https://raw.githubusercontent.com/lbao39913-png/Chengyin/main/images/preview-custom-2.png)

![设置首页卡片](https://raw.githubusercontent.com/lbao39913-png/Chengyin/main/images/preview-custom-3.png)

### 🔊 接管系统「音质音效」
- 系统里所有进入「音质音效」的入口（设置 → 声音与振动 → 音质音效 等）都会打开澄音
- 不修改、不替换小米原版「音质音效」应用

### 🛡️ 后台常驻
- 后台常驻固定开启，划掉后台后音效不会失效
- 模块自带守护脚本，开机自动恢复上次的设置
- 所有调节统一在系统设置的澄音卡片里进行（0.9.23 起模块页不再提供「打开」）

---

## 支持机型

### ✅ 已验证
| 机型 | 系统 | Root 方案 |
| --- | --- | --- |
| Redmi Turbo 4 | HyperOS 3（Android 16） | KernelSU + LSPosed |

### 🟡 已适配，待真机反馈
| 系统 | 说明 |
| --- | --- |
| HyperOS 4（Android 17） | 0.9.41 起按官方 OS4 固件适配，自动识别 OS3 / OS4，尚无真机实测 |

### 🟡 理论支持（未逐一测试）
满足下面三个条件的小米 / Redmi / POCO 机型，理论上都可以使用：
- 系统为 **HyperOS 1 / 2 / 3**（Android 14 及以上）
- 系统自带「音质音效」应用（包名 `com.miui.misound`）
- 已 Root，并安装了 LSPosed

例如：小米 14 / 15 系列、Redmi K70 / K80 系列、Redmi Turbo 3 / 4、Redmi Note 13 / 14 系列、POCO F6 / F7 系列等。

> 不同机型的设置页布局可能略有差别，如果卡片显示异常，欢迎联系作者反馈机型和系统版本。

### ❌ 不支持
- 未 Root 的手机
- 非小米系统（如 ColorOS、OriginOS、类原生等）：音效部分或许能用，但设置卡片和「音质音效」接管不会生效
- 没有「音质音效」应用的系统

---

## 下载
- GitHub：https://github.com/lbao39913-png/Chengyin/releases
- LSPosed 模块仓库：在 LSPosed 管理器「仓库」中搜索 Chengyin

---

## 环境要求
- Root：KernelSU / Magisk / APatch 任选其一
- LSPosed
- HyperOS 系统自带「音质音效」（com.miui.misound）

---

## 安装

1. 在 [Releases](https://github.com/lbao39913-png/Chengyin/releases) 下载最新的 `Chengyin-module-vX.zip`（澄音模块）
2. 在 KernelSU / Magisk / APatch 中刷入模块，**重启手机**
3. 打开 LSPosed → 模块 → 启用 **Chengyin**，作用域勾选：
   - 设置（com.android.settings）
   - 系统界面（com.android.systemui）
   - 音质音效（com.miui.misound）
   - 不要勾选「系统框架」
4. **再重启一次**
5. 打开 设置 → 首页澄音卡片，或进入「音质音效」，开始调音

### 从旧版（0.9.19 及以前）升级
0.9.20 起包名改为 `io.github.lbao39913_png.chengyin`。直接刷入新模块即可，安装时会自动迁移音效设置并卸载旧版；之后在 LSPosed 重新启用 Chengyin、勾选作用域，再重启。

### 更新
- 只更新 App：直接安装新的 `Chengyin-x.y.z.apk`（可覆盖安装 0.9.4x），然后重启「设置」或重启手机
- 0.9.44 起澄音会自动检查新版本；更早的版本需要手动安装一次新版，之后才有更新提示
- 模块有更新时：刷入新的模块 zip 后重启

### 卸载
- 在 Root 管理器中移除模块并重启，系统音效即恢复原样

---

## 常见问题

**设置首页没有出现卡片？**
确认 LSPosed 中已启用 Chengyin 并勾选了「设置」，然后重启手机。

**点「音质音效」还是原版界面？**
确认作用域勾选了「音质音效」，并重启。

**划掉后台后音效没了？**
请通过模块方式安装，模块自带后台守护。

**和其他音效模块冲突吗？**
同时开启多个全局音效模块可能会叠加或互相覆盖，建议只保留一个。

---

## 说明
- 本项目暂不公开源码，仅在 Releases 提供安装包
- 澄音为原创作品，未修改或分发小米官方应用
- 使用 Root 和 LSPosed 存在一定风险，刷机前请做好备份

## 作者与致谢
- 作者：阳光（原创代码）
- QQ：2484335691（也可在澄音右上角面板 → 关于澄音 中找到）
- UI 参考：酷安 @老颜吖（设置卡片与音效页的视觉风格参考了他的作品 Suyan，代码为原创）

---

© 2026 阳光. All rights reserved.
