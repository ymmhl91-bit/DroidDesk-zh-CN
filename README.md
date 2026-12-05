# DroidDesk 中文汉化版 (zh-CN)

> 本项目是 [orailnoor/DroidDesk](https://github.com/orailnoor/DroidDesk) 的**简体中文汉化分支**。
> 原项目：GPL-3.0，5k+ stars。本分支同样遵循 GPL-3.0。

## 这是什么

DroidDesk 让你的 Android 手机变成一台真正的 Linux 桌面电脑。不是终端，不是模拟器，而是一个完整的桌面环境——VS Code、Blender、Metasploit、本地 AI 都能跑。

接上显示器就是一台 Linux PC，拔掉线整套环境跟着手机走。

## 本汉化分支改了什么

**仅汉化 App 自身的界面文案，不动任何功能逻辑。**

- 汉化 **317 处** UI 字符串，涉及 **11 个 Dart 文件**
- 代码结构、类名、方法名、变量名 **零改动**
- 桌面环境本身（XFCE4 等）的语言不受影响，那是 Linux 系统层面的事

### 刻意保留英文的内容

| 内容 | 原因 |
|------|------|
| `DroidDesk`、`Termux`、`Firefox`、`Code OSS`、`LibreOffice`、`ImageMagick`、`PowerVR` | 产品名/软件名/硬件型号 |
| `System`（应用商店分类默认值） | 参与图标与配色判断，翻译会破坏逻辑 |
| `DroidDesk-Updater` | HTTP User-Agent 头，翻译会破坏更新请求 |
| `Dock` | 通用术语，中文语境直接沿用 |

## 下载 APK

前往 [Releases](../../releases) 页面下载最新 APK，或从 [Actions](../../actions) 的构建产物中获取。

> **注意**：本汉化版使用独立的签名密钥，**无法覆盖安装原版 DroidDesk**，反之亦然。切换版本需要先卸载。

## 自行构建

### 用 GitHub Actions（推荐）

Fork 本仓库后，Actions 会自动构建。签名需要配置 3 个 Secret：

| Secret | 内容 |
|--------|------|
| `DROIDDESK_KEYSTORE_BASE64` | keystore 文件的 base64 编码 |
| `DROIDDESK_KEYSTORE_PASSWORD` | keystore 密码 |
| `DROIDDESK_KEY_PASSWORD` | key 密码（PKCS12 格式下与上面相同） |

配置路径：仓库 → Settings → Secrets and variables → Actions → New repository secret

不配置也能构建，只是会用 debug 签名（能装能跑，但升级需要卸载重装）。

### 本地构建

```bash
cd app
flutter pub get
flutter build apk --release --target-platform android-arm64
# 产物：build/app/outputs/flutter-apk/app-release.apk
```

需要 Flutter 3.35+ 与 JDK 17。

## 应用汉化补丁到上游新版本

```bash
# 在原版仓库目录内
patch -p1 < droiddesk-zh-CN.patch
```

补丁可能随上游改动而失效，冲突时需手工处理。

## 系统要求

- ARM64 设备（不支持 32 位 / x86）
- Android 8.0 (API 26) 以上
- 有 Root 可用完整功能；无 Root 走 app 私有 Termux 用户空间

## 许可证

本项目遵循 **GPL-3.0**，与原项目一致。

原项目版权归 orailnoor 及贡献者所有。本汉化分支的修改部分同样以 GPL-3.0 发布。

详见 [LICENSE](LICENSE)、[NOTICE.md](NOTICE.md)、[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 致谢

- 原项目：[orailnoor/DroidDesk](https://github.com/orailnoor/DroidDesk)
- 底层依赖：Termux、Termux:X11、TUR、PRoot
