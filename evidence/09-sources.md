# 原始文件索引（可回溯）

本仓库里的证据都是从这里摘出来的。采集方式：设备 root 后 `adb shell su -c "dumpsys ..."`，
原始文件保存在采集机上。行号对应采集时的文件。

## 一、弹窗现场（2026-12-06 11:16:30）

| 文件 | 行 | 内容 |
|---|---|---|
| `hits/20261206-111629-sec/window_hit.txt` | 1–36 | 窗口完整属性（`FLAG_SECURE` / `appop=NONE` / 尺寸 / 焦点） |
| `hits/20261206-111629-sec/meta.txt` | 1–17 | 命中元信息（时间、构建号、命中原因、pid） |
| `hits/20261206-111629-sec/appops_hitpkg.txt` | 1–34 | 现场 appops |
| `hits/20261206-111629-sec/processes.txt` | 3521–3570 | HMS 进程持有的连接（第 3568 行 = 对快手 Service 的绑定） |
| `hits/20261206-111629-sec/package_hitpkg.txt` | 3090–3094 | 快手 `HwLocationService` 的 action 与保护权限 |
| `events_ring.log` | 1160–1163 | `am_uid_running` / `am_proc_start` / `am_proc_bound` / `am_uid_active` |
| `events_ring.log` | 1230, 1243, 1246 | 两次 `wm_create_activity` + `wm_new_intent` |
| `events_ring.log` | 1343 | 32.710 那次 uid 1000 代发 |
| `logcat_all.txt` | 3458 | `battery_status` 充电开始（28.904） |
| `logcat_all.txt` | 9695–9699 | 进程死亡时丢弃的排队广播 |

## 二、华为侧配置（`/data/user_de/0/com.huawei.hwid/shared_prefs/`）

| 文件 | 内容 |
|---|---|
| `com.huawei.hms.common_fence.xml` | 10 个应用的围栏登记；快手 = `huawei_poi_test_5`，endTime 12-06 23:59:59 |
| `noticeFence.xml` | `eventRules` 371 条（含快手 7002）、时段、曝光队列、WiFi 判点开关 |
| `HiAdKit_Brain_kitConfig.xml` | `firstWakeAppList` 24 个包（含快手）、采集开关 |
| `hiad_first_waked_apps.xml` | 首唤醒台账：`com.smile.gifmaker = 1796526989506`（11:16:29.506） |
| `activeForeground.xml` | 快手 11:16:28.424 进前台 / 11:16:29.008 退后台 |

## 三、权限与开关

| 文件 | 行 | 内容 |
|---|---|---|
| `pkg_smile_now.txt` | 3706 | `POPUP_BACKGROUND_WINDOW: granted=true` |
| `pkg_smile_now.txt` | 3732, 3735 | `ACCESS_FINE/COARSE_LOCATION: granted=false, USER_FIXED` |
| `pkg_smile_now.txt` | 3678 | `SYSTEM_ALERT_WINDOW: granted=false` |
| `dumpsys package androidhwext` | — | `Permission [com.huawei.permission.POPUP_BACKGROUND_WINDOW]: prot=normal` |
| `dumpsys appops` | — | `100000 (2\|deny)` / `100002 (2\|deny)`（19:11 快照） |
| `abtest/snaps/*/md5.txt` | — | `/data/system` 全量 641 个文件的 md5（5 份快照） |
| `abtest/snaps/*/files/hw_permission.db` | 表 `permissionCfg_0` | 快手行的权限位图 |

## 四、跨设备旁证

| 来源 | 内容 |
|---|---|
| `https://club.honor.com/cn/thread-29745686-1-1.html` | 2025-10-15，Magic6 至臻版，「录屏截图全是黑屏」 |

## 五、时间戳换算

本机时钟在取证期间出现过异常（部分华为组件写入的时间戳比真实时间快约 16.6 小时），
所以跨文件对时一律以 `logcat` 的 threadtime 为准。所有写进本文档的毫秒时间戳都来自 logcat 行首。

`1796526989506` → 2026-12-06 11:16:29.506
`1796572799000` → 2026-12-06 23:59:59
