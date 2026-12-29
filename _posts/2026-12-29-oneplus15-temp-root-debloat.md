---
layout: post2
title: 一加 15 免解锁临时 Root 与 ColorOS 17 精简记录
description: 不解锁 Bootloader、不写 /system，利用 Linux 内核漏洞拿到临时 root，把一加 15 的 479 个系统包精简到 348 个。
keywords: oneplus 15, root, coloros, debloat, kernel exploit, kernelsu
tags: [参考, Android]
typora-root-url: ../
typora-copy-images-to: ../assets/post-images
---

<table style="width:50%;margin:0 auto">
  <tr>
    <td width="50%"><img src="/assets/post-images/20261229162602.png" style="width:100%"></td>
    <td width="50%"><img src="/assets/post-images/20261229162601.png" style="width:100%"></td>
  </tr>
</table>

最近发现手上的一加 15（PLK110，ColorOS 17 / Android 17）预装了 400 多个应用，广告、遥测、快应用一堆，感觉非常不爽，决定想办法精简一下。按常规思路，精简预装应用要么解锁 Bootloader 刷 Magisk，要么 adb 直接卸载；这台机器不想解锁 BL，也不想写 `/system`、`/product`、`/vendor`，听说最近有 Linux 内核漏洞拿临时 root 的方法，于是决定试一下。先拿临时 root，再按 user 粒度卸载预装应用。

最终的成果如下（数字以当前设备实测为准）：

| 项 | 值 |
|---|---|
| 系统包总数 | 479（`dumpsys package` 去重，含已对 user 0 卸载的） |
| 当前已安装 | 348（`pm list packages`） |
| 已卸载 | 131（清单 133 项，其中 2 项固件中本就不存在） |
| 冻结 | 1（`com.coloros.bootreg`，`pm suspend`，仍计入已安装） |
| 分区 | `/system`、`/product`、`/vendor` 均未写入，dm-verity / AVB 完好 |
| Bootloader | 保持锁定，`verifiedbootstate=green` |

> 348 + 131 = 479 这个口径是在升级到 `PLK110_17.0.2.301` 之后实测的；早期记录的「434 → 337」是升级前不同时间点采的旧数字，包数量本身也变了，这里就不沿用了。

整个过程通过 adb 配合 pi 完成，操作记录整理在 `oneplus15-debloat` 目录下， 顺便记下这篇博客。

## 为什么用临时 root

解锁 BL 的代价不小：会清空数据；ColorOS 16.0.3.501 起还引入了硬件防回滚（ARB），解锁后刷第三方系统，再想刷回旧版官方系统会被挡住，版本只能升不能降；保修和部分银行应用检测也受影响。

但精简预装应用其实只需要一个 uid=0 的执行环境， 以及卸载状态的持久化。因为 `pm uninstall --user 0` 本来就不写分区，卸载状态天然持久， 所以临时 root 够用了——重启后 root 消失， 重跑一遍提权脚本即可， 精简成果不会丢。

## 选择内核漏洞

2026 年有一批让安卓手机免解锁 root 的内核漏洞利用，一开始看了两个：

| 候选 | 结论 |
|---|---|
| GhostLock（CVE-2026-43499） | 本机内核 `6.12.69-android16-6` 上 "primitive present, delivery infeasible" —— PGO 内联使 waiter 落在 `stack_fds` word=20，超出可控区 0–14 |
| CVE-2026-98260（POSIX CPU timer UAF） | 采用 |

GhostLock 在其他机型上有成功案例，但在这台机器的内核编译配置下，利用原语存在、投递却不可行。CVE-2026-98260 是 POSIX CPU timer 的 use-after-free，第一次 plant 3/3 命中（负载高的时候命中率会明显下降）。

GitHub 上 [YuKongA/CVE-2026-98260](https://github.com/YuKongA/CVE-2026-98260) 直接提交了预编译的 `timer` 二进制， 下载后校验一下 sha256 和 git 克隆的原件一致即可， 不用在本地装 NDK 或 Gradle， 这点非常方便。

## 提权过程

提权前先跑一遍诊断：

```bash
timer build    # 探测内核结构体偏移
timer ids      # 比对内核版本串
timer leak     # 泄漏基址（偶发失败，重试即可）
```

`timer leak` 偶尔会出现 `made=512 best=0 count=0`，重试几次就好，脚本里已经内置了 5 次重试。

最初直接裸跑 `timer` 也能拿到 root shell（`ROOT_SHELL_OK`），但进程退出时会留下 parked zombie，偶发引发 panic 重启。后来改用 KernelSU（v3.3.1）接管，稳定多了：

```
KSU_LOADED
su -c id → uid=0 context=u:r:ksu:s0
SELinux 恢复 Enforcing
```

plant 一次命中时没有 zombie 残留，也不会 panic。平时只需要执行 `./timer-root/run.sh root`，check、diag、root、verify 都在里面。

这里的坑也不少， 有几点需要注意：

1. 不要 kill `timer fake` 进程，它持有 fake cred page，清理只能靠重启；
2. 重启后 root 消失，重跑 `./timer-root/run.sh root` 即可，debloat 状态是持久的；
3. 升级系统前先确认新内核是否还带漏洞、利用工具是否支持，不要盲目升级。

## ColorOS 17 封了 adb shell

最早两批清理是 2026-09-19 前后做的，当时 adb shell 还能直接 `pm uninstall --user 0`。拿到 root 后再删第 3 批，就遇到了限制：

```
$ adb shell pm uninstall --user 0 com.heytap.browser
Failure [only root can delete system app for a particular user]
```

ColorOS 17 撤销了 adb shell 的 per-user 卸载权限，所以后续所有操作都包了一层 `su -c`：

```bash
adb shell su -c "pm uninstall -k --user 0 <pkg>"
```

## 卸载与冻结

大部分包直接卸载即可：

```bash
pm uninstall -k --user 0 <pkg>                # 卸载，保留数据
cmd package install-existing --user 0 <pkg>   # 恢复
```

少数包卸载会导致 bootloop，只能冻结：

```bash
pm suspend --user 0 <pkg>     # 冻结
pm unsuspend --user 0 <pkg>   # 解冻
```

典型的是 `com.coloros.bootreg`（开机向导 + 开机广告），权限给得很凶（`QUERY_ALL_PACKAGES`、`REBOOT`），社区清单普遍标注 "Cause bootloop after uninstall"，所以用 `pm suspend` 冻结，APK 保持完好。

> 一个小细节：`pm suspend` 成功时不返回 `Success`，而是返回 `Package ... new suspended state: true`，写脚本时需要匹配这个输出。

## 分批清理

清理按主题分了 15 批，每批之后确认三件事：包数下降、设备 uptime 连续、SELinux 仍是 Enforcing。

| 批次 | 内容 | 数量 |
|---|---|---|
| 1–2 | 预装应用（浏览器 / 视频 / 负一屏 / 侧边栏 / 车机等）+ 后台服务（日志 / 监控 / 遥测） | 43 |
| 3–5 | 预装应用 + 快应用框架 + 乐划锁屏 + 日志套件 | 24 |
| 6 | 遥测 / 广告 / 更新服务（更新包后来保留，见下文） | 19 |
| 7 | AOSP / ColorOS 杂项 + 激活 + 支付 | 17 |
| 8–10 | 手机管家 / 全局搜索 / 主题引擎 + 孤儿组件 + 跨设备互联 | 7 |
| 11–14 | 智慧云加速 + 隐私生态 + 工程模式 + 通知中心 + 定位服务 | 28 |
| 15 | 运营商遥测（`com.coloros.regservice`） | 1 |
| 补记 | BL 解锁入口 `com.coloros.deeptesting` | 1 |

> 合计 140 项。其中 7 个 OTA 包后来恢复并移出清单，清单变为 133 项；这 133 项里又有 2 项（`onetimeinitializer`、`devicestatisticsservice`）在固件里本就不存在，实际卸载 131 个。

其中几个比较有意思：

- `com.opos.ads` 是广告 SDK，`com.oplus.statistics.rom` 是 DCS 系统统计（遥测主通道），`com.heytap.openid` 是广告标识，这些都在遥测那批里删掉了。
- 智慧云加速 `com.oplus.acc.gac` 按包名关键字完全扫不出来，最后靠 `grep -rl "智慧云加速" --include=*.apk` 搜 APK 里的中文字符串才定位到。它的权限里有 `BIND_VPN_SERVICE`，实际上是通过本地 VPN 隧道把游戏流量导到 OPPO 服务器中转。
- `com.coloros.regservice` 是中国移动的终端自注册服务，本机 SIM 是中国联通，但它不按 SIM 运营商判断，装了就在跑，定期发 DM 心跳。
- 系统更新链路（`com.oplus.ota`、`com.oplus.sau` 等 7 个包）在批次 6 里删过，后来为了保留 OTA 功能又全部恢复，恢复不需要 root。

## 踩过的坑

### 通用精简清单不能照抄

我拉了 [universal-android-debloater](https://github.com/0x192/universal-android-debloater) 的 `uad_lists.json`（2400 条， 带官方建议等级）与本机包清单做交叉比对， 发现它标为 `Recommended`（安全可删）的包里居然有：

- `com.android.mms`——短信应用，删了收不到短信；
- `com.tencent.soter.soterserver`——微信指纹支付依赖；
- `com.heytap.mcs`——推送通道，删了收不到推送。

> 网上这类通用精简清单很多， 但不同机型、不同 ROM 版本差异很大， 只能当线索用， 最终还是要落在自己的机器上判断。

这次比对还发现 108 个 UAD 从未收录的厂商包， 这部分是通用清单覆盖不到的。

### 带 ContentProvider 的包不能删

删掉 `com.oplus.appplatform` 后重启，设备进入开机循环，uptime 到 72 秒就重启，`com.android.phone` 反复 FATAL。

原因是它提供了 `com.oplus.appplatform.settings` 这个 ContentProvider，`com.android.phone`、`com.oplus.subsys`、`com.android.systemui` 启动时都会去 `registerContentObserver`，provider 不存在就直接抛异常：

```
java.lang.SecurityException: Failed to find provider
  com.oplus.appplatform.settings for user 0
    at com.android.phone...
```

这个包平时运行时不报错， 只有开机才炸。恢复只需要一条命令， 不需要 root：

```bash
adb shell pm install-existing com.oplus.appplatform
```

所以删包前最好先查一下它有没有注册 ContentProvider：`dumpsys package <pkg> | grep -A5 Registered` 。真的遇到开机循环也不用慌， `install-existing` 还能救回来。

### `pm list packages` 里查不到的包

`com.coloros.regservice` 被 ROM 从 `pm list packages` 的输出里过滤掉了（加了 `-u` 也不显示）， 只有 `dumpsys package` 能看到， 之前用 `pm` 做的核对因此漏掉了它。后面复核都以 `dumpsys package` 为准：

```bash
adb shell 'dumpsys package | grep -E "^  Package \[" | sed "s/.*\[//;s/\].*//"'
```

### 没有系统副本的包恢复不了

`com.microsoft.skydrive`（OneDrive）的 `pkgFlags` 不含 `SYSTEM`， 纯 `/data/app`， 没有系统分区副本， 删了之后 `install-existing` 恢复不了， 只能重新装 APK。删之前查一下 `pkgFlags` 里有没有 `SYSTEM` 比较稳妥。

### 查不明用途的包

遇到路径名看不出用途的包，联网搜包名不如直接把 APK 解出来读 `resources.arsc` 里的中文文案：

```python
import zipfile, re
data = zipfile.ZipFile('x.apk').read('resources.arsc')
runs = re.findall(r'[\u4e00-\u9fff][\u4e00-\u9fff0-9A-Za-z·\s]{1,14}',
                  data.decode('utf-8', 'ignore'))
```

比如 `com.oplus.notificationmanager` 的文案里直接写着「使用无障碍功能识别屏幕上的内容以及你与应用的互动」， 一看就知道它跟微信来电一键接听有关。

### Eden 模拟器游戏列表变空

精简完成后，Eden 模拟器突然显示「找不到游戏」。怀疑是精简导致，于是做了一轮二分：全量恢复 474 个包，再逐批重新删除，每一档游戏列表都正常，107 个包全删后依然正常。

结论是跟精简无关， 应该是 SAF / ContentProvider 的临时状态， 被「全量恢复 → 重新删除」这个循环清掉了。下次遇到同样现象， 可以先 `am force-stop` 重启应用、重新添加游戏文件夹， 不行再全量恢复重删。

## 系统升级后再 root

2026 年 12 月底，ColorOS 推了 `17.0.2.301`（2026-12 安全补丁）。没有直接升，先搜了一下新版本还能不能临时 root，确认了两件事：

1. 新内核仍是 `6.12.69`（内核串从 `g242e1a07f878` 变成 `g5fd39602326e`），CVE-2026-98260 的上游修复版本是 6.12.112，漏洞没被修；
2. 社区工具（Shark-en / Awesome Temporary Root）已经把新内核串列进了支持表，不过属于「未真机验证」的 profile。

很多厂商只做安全补丁、不更新内核版本， 所以升级不等于漏洞被修复。确认过这两点之后， 升级是可以接受的。

升级后把 `run.sh` 的 `EXPECTED_KERNEL` 改成了内核串数组， 同时接受新旧两个内核串， 重跑提权， 一次成功：

```
uid=0(root) gid=0(root) context=u:r:ksu:s0
SELinux: Enforcing
kernelsu 221184 1 - Live
```

KernelSU 管理器显示「工作中【越狱模式】」。精简状态在升级后依然保留， 只是为保留 OTA 更新功能而恢复的 7 个包不再删了， 清单从 140 调整到 133。

> ARB 限制的是降级而不是升级。是否升级主要看两点：新内核是否还带漏洞， 以及利用工具是否支持这个内核串。

## 整理成脚本

整个流程最后固化成了一个小工程， 核心文件有：

- `debloat.sh`：卸载 / 冻结 / 恢复，全部走 `su -c`，支持 `--dry-run`、`--list`；
- `restore-bloatware.sh`：卸载包清单（现 133 项），恢复的唯一数据源；
- `timer-root/run.sh`：一键提权，含 sha256 校验、内核串比对和已 root 跳过护栏；
- `debloat-crossref.py`：与 UAD 清单交叉比对，生成针对本机的评估报告；
- `test-apk/`：冒烟测试，装一个 12 MB 的 F-Droid APK，验证系统安装器是否正常。

删掉 APK 安装扫描器（`com.oplus.stdsp`）和安装上报（`com.oplus.appdetail`）之后， 专门跑了 `adb install -r F-Droid.apk`， 结果是 Success， 系统安装器没受影响。

## 最后

这次折腾下来， 不解锁 BL、不动分区， 也能把 ColorOS 精简到基本可用的状态。临时 root 的代价只是重启后重跑一条命令， 换来的是随时可以回滚——删错了包， `pm install-existing` 就能装回来。

精简前还是要多做一点功课：通用清单只能参考， ContentProvider 和 `pkgFlags` 要多看一眼， 每批改完验证一次， 能重启验证就重启验证。

升级系统前，一定要先确认内核版本和利用工具的支持情况，不过只要不是大版本升级，安卓厂商一般也不会升级内核，所以小版本还是可以升级的。

