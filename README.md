# 安卓 6 老电视去广告：小米电视 4A / 夏普 CVTM648

零 root，只用 adb。面向 Android 6.0（API 23）的老电视，已在两台实机验证：

| 机型 | 系统 | 做法 |
|---|---|---|
| 小米电视 4A（MiTV4-ANSM0） | Android 6.0.1，固件 20.2.14.2035 | `settings` 键 + `--user 0` 卸包 |
| 夏普 CVTM648（CVTE 方案） | Android 6.0，build 2.93.200819 | `persist` 属性 + 断 OTA + 彻底卸包 |

![改造前后对比](screenshots/before-after.jpg)

## 来源

- **桌面 APK**：引用 CleanYourTV 项目（[cleanyour.tv](https://cleanyour.tv)，源码 [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv)），MIT，版权归 Gathin。Android 6 兼容分支来自 [qqwersde/my-tv-signal-android6](https://github.com/qqwersde/my-tv-signal-android6)。仓库里的 APK 是用该分支加 `-PlauncherMinSdk=23` 构建的**非官方副本**：`com.gathin.tvhome`，versionName 2.7 / versionCode 8，debug 签名。许可原文见 `apk/LICENSE-Gathin-MIT.txt`。
- **adb**：Google platform-tools 37.0.3 精简版，只留 `adb.exe` 和两个 dll，许可见 `platform-tools/NOTICE.txt`。
- **去广告方法与脚本**：本仓库自己写的，基于这两台机器的实测，未引用第三方脚本。
- **文档与脚本许可**：MIT，CrazyEric-668。

## 用法

**1. 开调试。** 电视 → 设置 → 关于 → 产品型号，连按 7 次；再进 开发者选项 → 打开 USB 调试。记下内网 IP，建议在路由器上绑定固定。

```powershell
.\platform-tools\adb.exe connect 192.168.1.50:5555
.\platform-tools\adb.exe devices
```

首次连接电视会弹授权框，选「始终允许」。

**2. 小米去广告**

```powershell
.\scripts\purge-ads-xiaomi.ps1 -Device 192.168.1.50:5555
```

**3. 夏普去广告**

```powershell
.\scripts\purge-ads-sharp.ps1 -Ip 192.168.1.50 -DryRun   # 先看现状，不改
.\scripts\purge-ads-sharp.ps1 -Ip 192.168.1.50
```

**4. 换桌面（可选，不装也能去广告）**

```powershell
.\scripts\install-launcher.ps1 -Device 192.168.1.50:5555
```

脚本没有默认 IP，`-Device` / `-Ip` 必填，不传会报错退出。`platform-tools` 已随仓库提供，不用另装 Android SDK。

## 踩过的坑

| 坑 | 说明 |
|---|---|
| `--user 0` 用错 | 小米要带：只摘 `/data` 覆盖层，恢复出厂能还原。夏普**不能**带：带了只摘覆盖层，`/system` 副本还在，重启接着跑 |
| 夏普顺序 | 先 `setprop` 关属性 → 卸 `com.sharp.fxc.upgrade` 断 OTA → 再卸广告包。反了会被云端推回来 |
| 小米 `com.xm.webcontent` | 第一次返回 Success，但 `installed` 仍是 true，要卸两遍 |
| 开机广告键不生效 | `boot_ad_switch` 写 0 后必须拔电源冷启动，遥控器重启读不到 |
| `pm disable-user` / `pm hide` | 两台都抛 `SecurityException`（shell uid 2000 改不动 uid 1000），别试 |
| `adb install` 失败 | 返回 `INSTALL_FAILED_USER_RESTRICTED`。改成 `push` 到 `/data/local/tmp`，再 `pm install -r -d` |
| `pm install-existing` 不存在 | Android 6 没有这条，也没有 `cmd`。卸掉的包只能靠恢复出厂回来 |
| 装桌面后 HOME 无效 | 必须授 `GET_USAGE_STATS`，否则 `HomeKeyService` 轮询抛 `SecurityException` 后自停 |
| 无障碍写不进去 | 要三段式：`accessibility_enabled 0` → 写服务名 → `1`，中间各等 500ms |
| 重启后连不上 | 网络调试常自动关闭，需重开；夏普 5555 端口重启后 1~5 分钟才可连 |
| 小米别卸的包 | `com.mitv.gallery`（相册/U 盘）、`com.mitv.screensaver`（时钟屏保）、`com.xiaomi.tweather`（天气） |

**夏普的七个开关**（`setprop` 置 0，shell 可写、重启保留）：`persist.sys.fxc.ad.screensaver`、`advert.launcher`、`ad.application`、`ad.prevideo`、`bootad.launcher`、`smartrecommend`、`spotlight`。

**小米要卸的四个包**：`com.miui.systemAdSolution`、`com.xiaomi.tv.gallery`、`com.duokan.videodaily`、`com.xm.webcontent`。前两个在 `/system/vendor/app` 有出厂副本，`--user 0` 撤不掉，无 root 无解。

**夏普要卸的五个包**（不带 `--user 0`）：`com.sharp.fxc.upgrade`、`com.fxc.bootad.bootadplayer`、`com.sharp.fxc.adservice`、`com.sharp.fxc.app.advert`、`com.sharp.fxc.lottery`。

## 风险

- 卸载不可逆。Android 6 没有 `pm install-existing`，还原只能恢复出厂设置。
- 夏普卸掉 `upgrade` 后不再检查固件更新，也不会自动更新应用。
- 只对上面两个型号实测过。Android 9+ 的机器权限模型不同，包名也不同，别照抄。

## 回滚

```powershell
.\scripts\restore-xiaomi.ps1 -Device 192.168.1.50:5555
.\scripts\restore-sharp.ps1 -Ip 192.168.1.50
```

能恢复推送、无障碍、`persist` 属性、原桌面。广告包装不回来，要恢复广告只能恢复出厂。

## 文件

```
platform-tools\   adb 37.0.3（adb.exe + 2 dll + NOTICE.txt）
apk\              桌面 APK 2.7（minSdk 23）+ 上游 MIT 许可
scripts\          purge-ads-xiaomi / purge-ads-sharp / install-launcher / restore-xiaomi / restore-sharp
screenshots\      改造前后对比图，桌面右上角网络名已打码
```

## License

三部分分别授权：文档与脚本 MIT / CrazyEric-668；`platform-tools` 见 `NOTICE.txt`；`apk` MIT / Gathin。

按本文操作造成的一切后果由操作者自行承担。
