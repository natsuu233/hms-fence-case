# 时间轴（文本版）

设备：BRE-AL80 / HarmonyOS 4.2.0.208 / Android 12 / SELinux Enforcing
日期：2026-12-06（+08:00）
来源：`logcat -b events` 环形缓冲、`dumpsys window`、`dumpsys appops`、`dumpsys activity processes`、
`logcat` 主缓冲。原始行见 [`09-sources.md`](09-sources.md)。

---

## 一、主链（毫秒级）

```
── 进程出生 ─────────────────────────────────────────────
11:16:24.859  am_uid_running: 10259
11:16:24.879  am_proc_start: [0,11016,10259,com.smile.gifmaker:push_v3,service,
                             {com.smile.gifmaker/com.yxcorp.gifshow.location.HwLocationService}]
11:16:24.906  am_proc_bound: [0,11016,com.smile.gifmaker:push_v3]
11:16:24.921  am_create_service: [0,245646442,.HwLocationService,10259,11016]

── 系统把它标成「活跃」─────────────────────────────────
11:16:24.920  am_uid_active: 10259

── 快手开始动手 ────────────────────────────────────────
11:16:27.714  am_create_service: [0,229576201,.ServiceStarterShellService,10259,11016]
11:16:27.781  悬浮窗请求被拒：SYSTEM_ALERT_WINDOW Reject
              （appops：SYSTEM_ALERT_WINDOW: ignore; rejectTime=+2s781ms）

── 弹窗 ────────────────────────────────────────────────
11:16:28.404  wm_create_activity: [0,209875134,6765,
              com.smile.gifmaker/...DisplayTrampolineActivity,NULL,NULL,
              kwai://gotham/path?status=0,276824064,10259,startActivityAsUser]
11:16:28.493  wm_create_activity: [0,193789084,6766,
              com.smile.gifmaker/com.yxcorp.gifshow.v2.container.GoActivity,
              NULL,NULL,NULL,276824064,10259,PendingIntentRecord]
11:16:28.529  wm_new_intent: [0,193789084,6766,...GoActivity,...,276824064,10259,startActivityAsUser]
11:16:30.888  [取证命中] 窗口 #12 GoActivity，fl=... SECURE，appop=NONE，mOwnerUid=10259

── 这之后才发生的事（所以可能充电不是原因，但值得怀疑）────────────────────
11:16:28.904  battery_status: [2,2,1,2,Li-poly]        ← 开始充电（晚 0.5 秒）
11:16:29.506  HMS「首唤醒」台账写入 com.smile.gifmaker
11:16:29.633  am_proc_start: [0,11430,1000,...,UsbReceiver,broadcast,...]
11:16:32.710  wm_new_intent: [...GoActivity,...,276824064,1000,PendingIntentRecord]
              ← uid 1000（system_server）代发同一次 Activity

── 结束 ────────────────────────────────────────────────
11:19:34.987  HwBroadcastQueue: process 11016 has died, drop BroadcastRecord{... SCREEN_OFF}
11:19:34.988  HwBroadcastQueue: process 11016 has died, drop BroadcastRecord{... ACTION_POWER_DISCONNECTED}
11:19:34.988  HwBroadcastQueue: process 11016 has died, drop BroadcastRecord{... ACTION_POWER_CONNECTED}
11:19:34.989  HwBroadcastQueue: process 11016 has died, drop BroadcastRecord{... BATTERY_CHANGED}
```

> `wm_create_activity` 里倒数第二个数字 `276824064` = `0x10800000`
> （`FLAG_ACTIVITY_NEW_TASK | 0x00800000`），倒数第一个是调用方：
> 两次都是 `10259`（快手自己），32.7 那次是 `1000`（系统）。

---

## 二、几个必须点出来的细节

### 1. 先试悬浮窗，被拒，才改成 Activity

11:16:27.781 快手尝试用 `SYSTEM_ALERT_WINDOW`（悬浮窗）弹，被系统直接拒绝；0.6 秒后它换了个做法：
起一个**自己的 Activity**。悬浮窗那套管控从此与这个窗口无关——因为它压根本不是悬浮窗。

```
appops（11:16 现场）：
  SYSTEM_ALERT_WINDOW: ignore; rejectTime=+2s781ms ago
窗口（11:16 现场）：
  ty=BASE_APPLICATION  appop=NONE
```

### 2. 弹窗比充电早 0.5 秒

`11:16:28.404` 弹窗 vs `11:16:28.904` 充电开始。而且 `11:06–11:16:28` 整段没有一条 `battery_status`
记录——手机此前一直在放电。所以**这一次**可能不是插电触发的。

### 3. 关键的那 30 毫秒

```
24.906  am_proc_bound: 11016
24.920  am_uid_active: 10259     ← 系统承认「快手的 uid 是活跃的」
```

3.5 秒后快手自己 `startActivity` 时，系统面对的已经不是「一个后台应用想弹窗」，
而是「一个刚被系统服务绑定、已被标记为 active 的应用，启动它自己的 Activity」。
后台启动（BAL）判定、悬浮窗管控、后台弹窗开关，都在这条判断之外。
**它没有被系统拦住，因为系统不认为它需要被拦。**

---

## 三、时间轴上「没有」的东西

- 11:06–11:16 之间：没有推送、没有充电、没有用户操作快手的记录。进程是被服务绑定拉起来的。
- 11:16 前后 ±15 分钟：没有任何一条针对 `op 100000` / `POPUP_BACKGROUND_WINDOW` / `Bal*` 的判定或拒绝日志。
- 快手的窗口上：没有任何 `SYSTEM_ALERT_WINDOW` 类型的 appop（`appop=NONE`）。
