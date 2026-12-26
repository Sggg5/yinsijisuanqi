# 计算器

专为 PICO OS 设计的**伪装计算器 + 系统级应用隐藏私密空间**（包名：`com.pico.calcvault`，显示名称：`计算器`）。  
**纯离线零网络权限设计**（已移除内置无线配对），通过电脑 **ADB 一键授权**（Shizuku 或 Device Owner），简单稳定、零折腾。

## 核心功能

- **计算器伪装入口**：桌面显示为深色现代风「计算器」，正常打开没有任何私密空间提示。
- **暗门解锁**：首次使用设置 4–8 位数字密码并按 `=` 确认；之后输入密码并按 `=` 即可进入私密空间，其余输入正常计算。
- **真正隐藏资源库图标**：支持隐藏 **VR 应用与 2D 安卓应用**（非虚拟容器，原生运行不掉帧）。
- **双 ADB 授权后端**：
  1. **Shizuku（推荐，无需删账号）**：电脑运行一次 `scripts\start-shizuku.ps1` 启动后，在 App 内点「立即授权」即可。
  2. **Device Owner（可选，重启永久生效）**：仅限未登录账号的新设备或恢复出厂后使用。
- **防窥与自动上锁**：
  - 进入私密空间后开启 `FLAG_SECURE` 防截屏/录屏，离开窗口自动锁回计算器；
  - 轻量后台服务 `AutoRelockService` 仅在有临时解锁应用时运行，检测目标应用退出或息屏后自动重新隐藏。
- **安全保护名单**：内置 `SafetyGuard`，禁止误隐藏本应用、Shizuku、`com.picoxr.launcher`、`com.picoxr.systemui` 等关键系统组件。

## 使用步骤（ADB 授权，最简单）

1. 前往 [Releases](https://github.com/Sggg5/yinsijisuanqi/releases) 下载最新 APK 并安装到 PICO 头显（或从源码构建）。
2. 电脑连接头显后，运行仓库里的脚本启动 Shizuku 服务：
   ```powershell
   .\scripts\start-shizuku.ps1
   ```
3. 打开资源库里的 **「计算器」**：
   - 首次按提示输入 **4–8 位数字 + `=`**，再次输入并按 `=` 确认密码。
4. 进入私密空间后点击顶部 **「立即授权」**，在弹窗中选择 **「始终允许」**。
5. 点击 **「添加」**，挑选任意 VR 或 2D 应用点击 **「隐藏并加入」**，应用会立即从资源库消失。

> *备注：使用 Shizuku 时，头显重启后重新运行一次 `scripts\start-shizuku.ps1` 即可。*

## 可选：Device Owner（重启不失效）

仅限未登录任何账号的新设备或恢复出厂后使用：

```powershell
adb shell dpm set-device-owner com.pico.calcvault/.admin.VaultDeviceAdminReceiver
```

## 应急恢复命令

如果忘记密码或需要手动恢复某个应用：

```powershell
adb shell pm enable --user 0 <应用包名>
```

（若使用 Device Owner 隐藏，请在私密空间「设置 → 恢复所有已隐藏应用」中恢复。）

## VibeLab 工程规范与工具链

| 配置项 | 当前版本 / 状态 |
| :--- | :--- |
| Gradle Wrapper | `8.13`（保留 `gradlew`、`gradlew.bat`、`gradle/wrapper/`） |
| Android Gradle Plugin | `8.13.2` |
| `compileSdk` / `targetSdk` | `35` / `35` |
| `minSdk` | `29` |
| Java / Kotlin 目标版本 | `17` |
| 应用包名 | `com.pico.calcvault`（唯一 `:app` 模块） |
| 网络权限 | 无（纯离线） |
| 3D 分层图标 & SDF | `icon_3d_layer_{0,1}.png`、`icon_3d_sdf_{0,1}.png`、`drawables_3d.xml`、`ic_spatial_launcher.png` |
| 签名配置 | 默认无内置密钥，支持云端平台签名；本地可通过未跟踪的 `keystore.properties` 启用自定义 Release 签名 |
| 依赖仓库 | 仅使用 `google()` 与 `mavenCentral()` |

## 从源码构建

```powershell
$env:JAVA_HOME = "<你的 JDK 17 路径>"
.\gradlew.bat testDebugUnitTest assembleRelease
```

构建产物位于 `app/build/outputs/apk/release/`。

## 开源协议

基于 [MIT License](LICENSE) 开源。
