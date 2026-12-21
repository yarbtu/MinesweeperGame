# 扫雷 · MinesweeperGame

> 一款用 Kotlin + Jetpack Compose 编写的原生 Android 扫雷游戏：经典规则、四档难度、无尽模式水桶救援、多语言与自动签名发布。

![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B-3DDC84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Kotlin-2.x-7F52FF?logo=kotlin&logoColor=white)
![UI](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4)
![Version](https://img.shields.io/badge/version-v1.0.0-blue)
![License](https://img.shields.io/badge/License-Apache--2.0-green)

## ✨ 项目简介

这是一款单机、离线可玩的扫雷游戏，保留经典扫雷的核心体验，同时加入了更大的棋盘挑战、爽快的动画音效与现代化界面。应用采用莫兰迪灰调配色与极简留白主页，适配手机和平板/横屏布局。

## 🎮 游戏模式

| 难度 | 棋盘 | 雷数 | 特色 |
| --- | --- | --- | --- |
| 初级 | 5 × 5 | 4 | 快速上手 |
| 中级 | 10 × 10 | 25 | 经典体验 |
| 高级 | 30 × 16 | 80 | 大棋盘挑战 |
| 无尽 | 2000 × 1000 | 450,000 | 可拖动/缩放探索，踩雷后可用水桶浇灭并继续 |

### 核心玩法

- **首点安全**：第一次点击保证不是雷。
- **自动展开**：空白区域自动扩散，支持快捷展开（chord）。
- **标记系统**：旗子 / 问号循环标记，支持哑雷显示。
- **无尽模式救援**：踩雷后进入约 1.7 秒引燃倒计时，把水桶拖到着火方块即可浇灭变哑雷并继续游戏；未及时浇灭则爆炸失败。
- **丰富反馈**：翻格碎裂、爆炸、通关水浪与彩纸动画，搭配音效与震动反馈。
- **自动存档**：未完成的经典棋局自动保存，主页可「继续上次」。
- **纪录系统**：记录各难度最快通关、最大破除方块与连胜等数据。

## 🌍 多语言

界面跟随系统语言自动切换，当前支持 9 种语言：

- 简体中文 / 繁體中文 / English / 日本語 / 한국어 / Deutsch / Español / Français / Русский

## ⚙️ 设置

- 音效开关（默认开启）
- 轻松音乐开关（默认关闭）
- 震动开关（默认开启）
- 清空纪录

## 🛠 技术栈

- **语言**：Kotlin
- **UI**：Jetpack Compose + Canvas 自绘棋盘
- **架构**：单模块 `app`，包名 `com.saolei.app`
- **数据存储**：SharedPreferences
- **音频**：SoundPool / MediaPlayer
- **构建**：Gradle 8.9 + Android Gradle Plugin，JDK 17，Android SDK 35
- **最低系统**：Android 8.0（API 24），目标 API 35

## 📁 目录结构

```text
SaoleiApp/
├─ settings.gradle.kts / build.gradle.kts / gradle.properties
└─ app/
   ├─ build.gradle.kts
   └─ src/main/
      ├─ AndroidManifest.xml
      ├─ java/com/saolei/app/
      │  ├─ MainActivity.kt          入口、初始化
      │  ├─ I18n.kt                  多语言文本管理
      │  ├─ game/Level.kt            四个难度档位
      │  ├─ game/GameEngine.kt       扫雷核心逻辑与存档序列化
      │  ├─ data/Store.kt            纪录 / 设置 / 未完成棋局
      │  ├─ audio/Sfx.kt             音效、背景音乐与震动
      │  └─ ui/                      Compose 页面与自绘组件
      └─ res/
         ├─ drawable/                插画、图标、水桶/透视眼素材
         ├─ raw/                     音效与背景音乐
         ├─ values/                  默认中文字符串与主题
         └─ values-*/                多语言资源
```

仓库中的 `SaoleiApp.zip` 是用于 GitHub Actions 自动构建的源码压缩包；工作流会自动解压并编译，不需要在仓库根目录展开源码。

## 🚀 构建

### 使用 Android Studio

使用 Android Studio（Ladybug / 2024.2 及以上）打开 `SaoleiApp` 目录或解压 `SaoleiApp.zip` 后的 `SaoleiApp` 目录，等待 Gradle 同步完成即可运行。

### 命令行构建

需要：

- JDK 17
- Android SDK 35（platform + build-tools 35.0.0）
- Gradle 8.9

```bash
# Debug
gradle -p SaoleiApp :app:assembleDebug

# Release（需配置签名环境变量）
KEYSTORE_FILE=/path/to/keystore \
KEYSTORE_PASSWORD=your_store_password \
KEY_ALIAS=your_key_alias \
KEY_PASSWORD=your_key_password \
gradle -p SaoleiApp :app:assembleRelease
```

## 🤖 GitHub Actions 自动签名

仓库内置工作流 [`.github/workflows/android-release.yml`](.github/workflows/android-release.yml)：

- **触发方式**
  - 推送到 `main` 分支
  - 推送 `v*` 标签
  - 在 Actions 页面手动点击 **Run workflow**
- **构建流程**
  1. 安装 JDK 17 与 Android SDK 35
  2. 解压 `SaoleiApp.zip`
  3. 从 Secrets 解码签名 keystore
  4. 执行 `gradle :app:assembleRelease` 生成已签名 APK
  5. 上传构建产物 `saolei-release-apk`
  6. 推送 `v*` 标签时自动发布 GitHub Release 并附带 APK


## 📄 License

本项目基于 [Apache-2.0](LICENSE) 许可证开源。
