# 开关 A/B：它到底写在哪，有没有生效

结论先说：**开关是真的生效了，而且写得非常干净——它只改了一个文件、一行、一位。
问题不在"没写进去"，在于 11:16 那条路径上没有读它。**

---

## 一、实验设计

| 项 | 说明 |
|---|---|
| 目标 | 找出「权限管理 → 后台弹窗」这个开关改关了之后，系统把状态写在哪 |
| 方法 | 每拨一次开关，对整个 `/data/system` 取全量 md5（641 个文件）+ 关键文件原始拷贝 + `dumpsys appops` / `dumpsys package` |
| 噪声控制 | 开关不动、静置 108 秒再取一次，先测出「哪些文件会自己变」 |
| 采集 | root 侧每 1 秒轮询 12 个候选文件的 mtime/md5，一变化自动快照 |
| 时间 | 2026-12-06 16:39 – 16:46 |

## 二、快照

| 快照 | 时刻 | 开关状态 | 说明 |
|---|---|---|---|
| `off1` | 16:39:00 | 关 | 首次 OFF |
| `off2` | 16:40:48 | 关 | 108 秒后，测噪声 |
| `auto1` | 16:44:40 | 关 | 自动触发（用户已把手指放到开关上） |
| `auto2` | 16:44:43 | **开** | 自动触发：3 秒后检测到权限文件变化 |
| `on3` | 16:46:27 | 开 | 人工稳定后复查 |

## 三、噪声基线（开关不动，108 秒）

`/data/system` 里会自己变的 7 个文件：

```
display-manager-state.xml      HyperHoldNandLife        job/jobs.xml
prelaunch.db                   users/0/settings_global.xml
users/0/settings_secure.xml    users/0/settings_system.xml
```

`hw_permission.db`、`policy`、`permission_request_ext.xml`、`app_mdm_permissions.xml`、
`appops.xml` 这些权限相关文件，**静置时完全不变**。

→ 所以下面的差异可以直接归因给开关。

## 四、OFF → ON 的全量 diff（641 个文件）

```
CHANGED  /data/system/hw_permission.db
CHANGED  /data/system/display-manager-state.xml     ← 噪声
CHANGED  /data/system/users/0/settings_system.xml   ← 噪声
CHANGED  /data/system/users/0/settings_secure.xml   ← 噪声
CHANGED  /data/system/users/0/settings_global.xml   ← 噪声
CHANGED  /data/system/job/jobs.xml                  ← 噪声
```

6 个变化里 5 个在噪声名单上。**真正因为拨开关而变的，只有 `hw_permission.db` 一个文件。**

注意：`appops.xml` **没有变**。也就是说这个开关根本不写标准的 appops 库。

## 五、`hw_permission.db` 里变了什么

表 `permissionCfg_0`，快手这一行（`packageName=com.smile.gifmaker`, `uid=10259`）：

| 快照 | 开关 | `permissionCfg` 的第 51 位 | 与 `permissionCode`（默认值）的差异位 |
|---|---|---|---|
| off1 | 关 | **1** | `{53}` |
| off2 | 关 | **1** | `{53}` |
| auto1 | 关 | **1** | `{53}` |
| auto2 | 开 | **0** | `{51, 53}` |
| on3 | 开 | **0** | `{51, 53}` |

- 关 → 开：第 51 位 1→0
- 开 → 关（当晚拨回）：第 51 位 0→1（复查数据库已恢复为 1）

`permissionUserSet` 字段里第 51 位同样是 1——系统自己记着「这一位是用户手动设置的」，
不是默认值，不是云端下发。

**这一位就是开关的唯一落点。** 整个 `/data/system` 没有第二个地方记这件事。

## 六、同一时刻 appops 的读数

开关关闭期间抓的 `dumpsys appops`，快手那一段：

```
Uid u0a259:
  Package com.smile.gifmaker:
    100000 (2|deny)
    100002 (2|deny)
```

`100000` 是华为私有的 op 编号（标准 AOSP 里没有），中文名就是「后台弹窗」。

但 `appops.xml` 在开关前后**没有变化**——所以这个值不是从标准 appops 库里来的，
而是运行时由华为自己的权限层（`HwAppOpsServiceMgr`）合成出来的。

## 七、诚实边界

- 第 51 位「1=禁止 / 0=允许」的方向，是我从开关状态反推的；华为没有公开文档。
  但**双向翻转**（关→开→关，位值 1→0→1）已经排除了巧合。
- 我**没有**证明「11:16 那一刻这一位是 1」。我只有：12-05 就把开关关了、
  16:39 的快照是关、当晚的数据库仍为 1。中间 11:16 弹了一次。
- 我**没有**证明系统在这条路径上"故意"跳过这一位。我能证明的是：
  ±15 分钟的日志里**不存在**任何一条针对该 op / 该权限的判定或拒绝记录，
  而弹窗窗口本身 `appop=NONE`，不属于任何 op 的管辖范围。

## 八、真正扎人的地方

一个用户以为自己关掉的开关，系统确实认真记下来了——
写在一个私有数据库的某一位上，还标注"用户手动设置"。

然后它被一个用户看不见的进程、用一条用户碰不到的通道、弹出了一个用户截不了图的窗口。
**开关没有失效。它只是管不到那条路。**
