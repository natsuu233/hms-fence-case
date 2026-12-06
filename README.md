# 华为「后台弹窗」开关与本机快手弹窗 —— 一份可核对的取证记录

> 2026-12-06，设备 BRE-AL80（HarmonyOS 4.2.0.208 / Android 12）。
> 我在当天上午 11:16 抓到一次快手（`com.smile.gifmaker`）在后台弹出的全屏广告。
> 我的「后台弹窗」开关当时是关的，窗口还带 `FLAG_SECURE`（截不了图、录屏是黑的）。
>
> 下面所有内容都来自这台机器上的原始记录（`dumpsys`、`logcat -b events`、系统 `shared_prefs`、`sqlite` 库）。
> 每条结论都标了「已核对 / 推断 / 不知道」。**推断和不知道的部分不算证据**。

---

## 一、结论摘要

1. **弹窗是快手自己弹的，但它是被系统叫醒的。** 窗口 `mOwnerUid=10259`（快手），两次
   `wm_create_activity` 的 `callingUid` 也都是 10259；而在此之前 3.5 秒，是 HMS Core
   （`com.huawei.hwid`，uid 10100）通过一个**签名级保护**的地理围栏通道把快手的进程 bind 起来的。
2. **「后台弹窗」开关确实生效了，只是这条路径上没人读它。** 开关的落点是
   `/data/system/hw_permission.db` 里该应用权限位图的第 51 位（关=1，开=0）。A/B 前后比对
   `/data/system` 全量 641 个文件，排除静置时也会自己变的噪声后，**只有这一个文件变了**，
   而库里快手那一行**只翻了这一位**。但 11:16 的整条路径上，没有任何一次针对该状态的判定记录。
3. **弹窗窗口不受任何 op 级管控**：`ty=BASE_APPLICATION`、`appop=NONE`。它是应用自己的
   Activity，不是悬浮窗——所以「显示在其他应用上层」那套开关天然碰不到它。
4. **华为自己的配置里，快手是「场景曝光」名单上的第 7002 号**（抖音 7001、拼多多 7003、
   支付宝 7005……）。快手还被登记了 POI 标签 `huawei_poi_test_5`，HMS 的「首唤醒」台账
   记下了 11:16:29.506。快手自己**没有**定位权限。
5. **这个窗口禁止截屏。** `fl=... SECURE`。一年前另一位用户在另一个机型上描述过同一个特征
   （「录屏截图全是黑屏」）。

---

## 二、设备与软件

| 项 | 值 |
|---|---|
| 机型 | BRE-AL80 |
| 系统 | HarmonyOS 4.2.0.208（C00E205R1P9），Android 12 / API 31 |
| Build fingerprint | `HUAWEI/BRE-AL80/HWBRES-H:12/HUAWEIBRE-AL80/104.2.0.208C00:user/release-keys` |
| 涉事应用 | `com.smile.gifmaker`（快手 14.9.10.50692，uid 10259，华为应用市场安装，渠道 `huawei_preload_default`） |
| 系统服务 | `com.huawei.hwid`（HMS Core，uid 10100） |

取证需要 root（读 `/data/system`、`dumpsys window` 的完整属性、系统 `shared_prefs`）。
**普通用户不需要 root 也能核对第 2、3 条**，见第七节。

---

## 三、时间轴

完整版见 [`timeline.md`](timeline.md)。一分钟版：

```
11:16:24.879  系统起进程 11016（uid 10259），reason=service，绑的是快手的 HwLocationService
11:16:24.906  am_proc_bound
11:16:24.920  am_uid_active: 10259        ← 系统把快手标成「活跃」
11:16:27.781  快手尝试悬浮窗 → 被系统拒绝（SYSTEM_ALERT_WINDOW Reject）
11:16:28.404  快手自己 startActivity（透明中转页 DisplayTrampolineActivity，callingUid=10259）
11:16:28.493  快手自己拉起 GoActivity（callingUid=10259，PendingIntentRecord）  ← 弹窗出现
11:16:28.904  手机开始充电（比弹窗晚 0.5 秒 —— 充电可能不是这次的原因）
11:16:29.506  HMS 的「首唤醒」台账记下 com.smile.gifmaker
11:16:32.710  uid 1000（system_server）代发同一次 GoActivity
11:19:34      快手进程 11016 死亡，弹窗结束
```

---

## 四、证据索引

| 文件 | 内容 | 关键点 |
|---|---|---|
| [`evidence/01-window.txt`](evidence/01-window.txt) | 弹窗窗口的完整属性 | `FLAG_SECURE` / `appop=NONE` / `mOwnerUid=10259` |
| [`evidence/02-events.txt`](evidence/02-events.txt) | 系统事件流原始行 | `am_proc_start` → `am_uid_active` → `wm_create_activity` → 充电 |
| [`evidence/03-appops.txt`](evidence/03-appops.txt) | 现场 appops | 悬浮窗被拒 +2s781ms、位置全 ignore |
| [`evidence/04-permissions.txt`](evidence/04-permissions.txt) | 权限状态 | `POPUP_BACKGROUND_WINDOW` granted=true（normal，装即授予） |
| [`evidence/05-hms-bind.txt`](evidence/05-hms-bind.txt) | 「谁把它叫醒」 | HMS 进程里挂着对快手 Service 的 ConnectionRecord |
| [`evidence/06-huawei-config.txt`](evidence/06-huawei-config.txt) | 华为侧围栏/曝光配置 | 快手=7002、`huawei_poi_test_5`、首唤醒台账 |
| [`evidence/07-switch-ab.md`](evidence/07-switch-ab.md) | 开关 A/B | 5 份快照，只有第 51 位翻转 |
| [`evidence/08-cross-device.md`](evidence/08-cross-device.md) | 跨设备旁证 | 2025-10 荣耀俱乐部「录屏全黑」 |
| [`evidence/09-sources.md`](evidence/09-sources.md) | 原始文件 / 行号 | 每条证据可回溯 |

---

## 五、我确认的 / 我推断的 / 我不知道的

**已核对（有原始记录，可逐条重放）**

- 11:16 的弹窗窗口属于快手，带 `FLAG_SECURE`，是 activity 窗口（`appop=NONE`）。
- 起进程的原因是「绑定 `HwLocationService`」，绑定方是 HMS Core（uid 10100）。
- 最后两次 `startActivity` 的调用方是快手自己（10259）。
- 「后台弹窗」开关在系统里的落点是 `hw_permission.db` 的权限位第 51 位，且随开关翻转。
- 快手没有定位权限（FINE/COARSE 均 `granted=false` + `USER_FIXED`，appops 为 ignore）。
- 华为的 `noticeFence` 配置里存在 `{"pk":"com.smile.gifmaker","tp":"7002"}` 这条规则。
- 窗口在 11:19:34 随进程死亡而消失。

**推断（有间接证据，但没抓到直接日志）**

- 11:16:24 那一刻触发的是「POI/场景」判定（华为侧不落这条日志，`notifyTime` 全为 0）。
- 被系统 bind → 进程被标 active → 后续 startActivity 不再走后台启动判定，这条因果链是从
  `am_uid_active` 的时间点推出来的，没有抓到框架里的判定代码。
- 「开关为什么没拦住」的机制同上：op 100000 只在某些启动路径上被查询，而这次不在。
- `huawei_poi_test_5` 这个标签是华为侧下发的（快手没有定位权限，理论上注册不了围栏）。

**不知道**

- 华为下发这份配置的条件、频次、是否与商业投放绑定。
- 那条 `tp=7002` 规则与「曝光」之间的具体计价/结算关系。本机只看到配置和台账，看不到合同。
- 11:16:24 那一下的精确触发条件（进入围栏 / WiFi 匹配 / 队列到点）。
- `hwFlg=0x100`（华为私有 Intent 标志）的含义。

---

## 六、脱敏说明

已从本仓库中**移除**：设备序列号、IMEI、Android ID、手机号、华为账号标识、广告标识
（OAID/adsUUID）、Wi-Fi BSSID、经纬度、城市代码、完整已安装应用清单。

保留：包名、uid、pid、毫秒级时间戳、系统构建号、窗口属性、权限位图。
这些是取证的核心，且不指向具体自然人。

---

## 七、怎么自己核对（不需要 root）

1. **看开关有没有真的落地**
   `adb shell dumpsys appops | grep -A2 "Package com.smile.gifmaker"` —— 看 `100000` 那行的值。
   （`100000` 是华为私有的「后台弹窗」op，不同版本编号可能不同，以实际 dump 为准。）
2. **看弹窗窗口是不是 `FLAG_SECURE`**
   弹窗出现时 `adb shell dumpsys window | grep -B2 -A20 "smile.gifmaker"`，
   找 `fl=` 里有没有 `SECURE`，以及 `appop=` 是不是 `NONE`。
3. **看是谁起进程的**
   `adb logcat -b events | grep am_proc_start` —— 看快手的进程是不是 `reason=service`。

---

## 八、边界声明

本文只陈述**我在自己设备上观测到的事实**及其技术解释，不构成对任何公司的主观意图、
商业合同或法律责任的认定。原始记录可复查；若我的某条推断与你的证据冲突，以证据为准。
