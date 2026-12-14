# AI 交接文档 — KSU Root（prague / CVE-2026-98260）

> 这份文档写给**接手这个仓库的 AI 助手**，不是给最终用户看的。
> 目标：20 分钟内知道这个 App 在做什么、代码怎么组织、哪里是雷区、当前进度到哪、下一步干什么。
>
> 与其它文档的分工：`README.md` 面向用户（怎么装、怎么用），`AI-GUIDE.md` 偏故障判据，`CHANGELOG.md` 是全量版本史。本文件是**接手上下文**。
>
> 最后更新：**2026-12-15**（对应 v1.2.10 / versionCode 42，OS4.0.7.0 已真机验证，一次成功）

---

## 0. 30 秒速览

| 问题 | 答案 |
|---|---|
| 这是什么 | 小米 REDMI K90 Max（代号 `prague`）**专用**的一键临时 root App |
| 靠什么 | CVE-2026-98260（POSIX CPU timer UAF）拿 uid=0，再 `finit_module` 加载 SukiSU Ultra 的 LKM |
| 现在什么状态 | v1.2.10 已发布并推送；OS4.0.7.0.XAACNXM 真机验证通过（2026-12-15，一次成功） |
| 支持范围 | **只有 prague + 内核 `6.12.69-android16-6-g586bfab1b9c5-abogki536749445-4k`** |
| 唯一的成功判据 | `adb shell "su -c id"` 输出 `uid=0` |
| 最大的三个雷 | ① 任何中间层 PASS 都不算成功 ② 失败可能直接 panic 重启 ③ 临时 root 重启即失效 |
| 下一步该做什么 | 没有必须做的；候选见 §9.4 |

**如果你只有 3 分钟**，读 §0、§9.3（失败模式）、§10（禁忌），然后跑 §12 的自检清单。

---

## 1. 一句话说明

用户点「开启 root」，App 通过 **Shizuku** 拿到 `shell`(uid=2000) 权限，执行上游预编译的 exploit 二进制利用 **CVE-2026-98260** 拿到 uid=0，然后加载 **SukiSU Ultra** 的内核模块（LKM），最终让 `su` 可用（唯一判据是 `su -c id` 成功，不依赖 `/system/bin/su` 文件存在 —— 见 §9.2）。

**临时 root**：LKM 是 `finit_module` 动态加载的，没有签名也没有持久化，**重启即失效**。这是有意为之 —— 设备 BL 锁死（`ro.boot.flash.locked=1`），不能刷 boot.img，只能走运行时加载。

**只支持这一款设备、这一个内核版本。** 指纹或内核不匹配会 `TARGET_PROFILE_GATE_FAIL` 退出，这是设计行为，不是 bug。

---

## 2. 环境与命令

| 项 | 值 |
|---|---|
| 仓库路径 | `F:\agent\.dsh\ungrouped\ksu-root-apk` |
| 远程仓库 | `https://github.com/wanwuzhishi/ksu-root.git`（默认分支 **`main`**，不是 master） |
| 目标设备 | REDMI K90 Max，`prague` / `2604FRK1EC`，adb 序列号 `958DJBWGV8ONDM4P` |
| 系统 | OS4.0.7.0.XAACNXM（Android 17 / SDK 37；2026-12-15 从 4.0.6.0 走 OTA 上来） |
| 内核 | `6.12.69-android16-6-g586bfab1b9c5-abogki536749445-4k` |
| 指纹 | `Redmi/prague/prague:17/CP2A.260605.016/OS4.0.7.0.XAACNXM:user/release-keys` |
| Android SDK | `D:\dev\android-sdk`（build-tools 36.0.0） |
| NDK | `D:\dev\android-sdk\ndk\28.2.13676358`（r28；README 里写 r29，以实际为准） |
| Gradle | `./gradlew`（wrapper 已在仓库内，Gradle 9.1.0） |

### 2.1 只编译 Kotlin（改 UI 时用）

```bash
cd "F:/agent/.dsh/ungrouped/ksu-root-apk"
./gradlew compileDebugKotlin --no-daemon 2>&1 | grep -E "^e:"
```

### 2.2 出 APK

```bash
./gradlew assembleDebug --no-daemon
ls -l app/build/outputs/apk/debug/app-debug.apk
sha256sum app/build/outputs/apk/debug/app-debug.apk
```

> 注意：Gradle 报 `UP-TO-DATE` 是正常的，说明输入没变、产物就是上次那份。**不要**用 `grep BUILD SUCCESSFUL` 当作「改动已生效」的证据（见坑 6）。

### 2.3 装机

```bash
MSYS_NO_PATHCONV=1 adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell dumpsys package com.ksuroot.app | grep -E "versionCode|versionName" | head -2
```

> **Git Bash 里一定要加 `MSYS_NO_PATHCONV=1`**，否则 `/data/local/tmp` 会被改写成 `C:/Program Files/Git/data/...`。

### 2.4 发版（完整流程，2026-11-24 实际跑过）

```bash
# 1. 改 versionCode / versionName + CHANGELOG.md
# 2. 提交
git add -A && git commit -m "release: v1.2.11 (versionCode 43) — ..."
# 3. 构建并核验 APK（版本号 + 关键 manifest 节点）
./gradlew assembleDebug --no-daemon
AAPT=/d/dev/android-sdk/build-tools/36.0.0/aapt2.exe
"$AAPT" dump badging app/build/outputs/apk/debug/app-debug.apk | head -1
"$AAPT" dump xmltree --file AndroidManifest.xml app/build/outputs/apk/debug/app-debug.apk | grep -A6 "E: queries"
# 4. 打 tag 并推送
git tag -a v1.2.11 -m "v1.2.11 (versionCode 43)"
git push origin main && git push origin v1.2.11
# 5. 建 release（APK 要用目标文件名做副本再上传，gh 取的是文件名）
cp app/build/outputs/apk/debug/app-debug.apk /tmp/ksu-root-v1.2.11-debug.apk
gh release create v1.2.11 /tmp/ksu-root-v1.2.11-debug.apk \
  --title "v1.2.11 — ..." --notes-file /tmp/notes.md
```

**发版要点**：

- 仓库**没有签名配置**（`app/build.gradle.kts` 里没有 `signingConfig`），所以历来发布的都是 **debug APK**，命名 `ksu-root-vX.Y.Z-debug.apk`。
- 上传后必须确认 `draft=false`。历史上出现过 API 抖动导致 APK 传上去了但停在 draft：`gh api repos/wanwuzhishi/ksu-root/releases/<id> --jq '.draft'`，必要时 `gh release edit vX.Y.Z --draft=false`。
- release notes 里要写 **APK sha256**，方便用户校验。

---

## 3. 架构与数据流

```
MainActivity (UI，传统 View + XML，没上 Compose)
  │  状态卡 / 管理器选择 / 开启 root / 导出日志
  ▼
RootController (编排，全部 suspend 函数)
  │  runSteps() 五个阶段
  ▼
ShizukuHelper (以 shell uid=2000 执行命令)
  │  exec(cmd, timeoutSec) → stdout+stderr 合并字符串
  ▼
ptyrun (app/src/main/cpp/ptyrun.c，预编译 421,512 B)
  │  forkpty() 起子进程，把 pty 输出转给 stdout
  │  为什么需要它：exploit 会 setsid/ioctl 拿控制终端，
  │  直接 Runtime.exec() 起的话没有 pty，行为会不一样
  ▼
pk64560 (上游预编译 ET_EXEC，2,296,288 B)
  │  CVE-2026-98260 提权链，见 §6
  │  成功后起一个 interactive root child（常驻）
  ▼
ksu_load_setup.sh (注入到 root child 执行)
  │  检查模块状态 → 必要时 ksud late-load → 等 su → 关 shell_su_adb_only
  ▼
sukisu-prague.ko (646,392 B)
```

### 五个阶段（`RootController.kt:377-475`，`runSteps()` 在 367 行）

| 阶段 | 做什么 | 失败会怎样 |
|---|---|---|
| `[1/5]` 检查 Shizuku | `Shizuku.pingBinder()` + 权限检查 | 直接返回，提示装 Shizuku |
| `[2/5]` 部署载荷 | `mkdir WORK_DIR` → 逐个 asset 比对 **sha256** → 不一致就重写 → `chmod 755` → 抽 ksud | 返回，不碰内核 |
| `[3/5]` 检查内核环境 | `grep -ci kernelsu /proc/modules`（只读，**失败不阻断**） | 仅日志 |
| `[4/5]` 跑 exploit | `ptyrun pk64560 --run`，独立线程读 + 队列轮询 | 按 `ExploitOutcome` 决定标不标 dirty |
| `[5/5]` 验证 su | 每 5 秒跑一次 `su -c id`，最多 4 分钟 | 提示重启 |

**关键设计**：`[4/5]` 结束后不看退出码，看日志里有没有 `KERNEL_STATE_RESTORE_PASS dirty=0` —— 因为 exploit 在 stage0 之后任何一步失败都会走 `bridge_cleanup` 复原内核，退出码一样但内核状态天差地别。判断封装在 `ExploitOutcome`（`GATE_REFUSED` / `CLEAN_RESTORE` / `TOUCHED`）。

---

## 4. 文件地图

```
app/src/main/
├── AndroidManifest.xml          # 有 <queries> 声明（见坑 12）
├── assets/
│   ├── pk64560                  # 2,296,288 B   上游 98260 payload（核心，见 §6）
│   ├── sukisu-prague.ko         # 646,392 B     SukiSU 的 LKM
│   ├── ptyrun                   # 421,512 B     伪终端包装器（预编译）
│   ├── kp_arm.sh                # 647 B         kprobe 布防脚本（v1.2.x 已不用，保留兼容）
│   └── ksu_load_setup.sh        # 2,978 B       root shell 里执行的收尾脚本
├── cpp/ptyrun.c                 # 134 行，ptyrun 源码（改了要交叉编译再覆盖 assets/ptyrun）
├── java/com/ksuroot/app/
│   ├── MainActivity.kt          # 757 行  UI + ABOUT_HTML + 成功弹窗（showSuccessDialog:407）
│   ├── RootController.kt        # 865 行  编排 + 部署（ensureFiles:510）+ 日志解析
│   └── ShizukuHelper.kt         # 129 行  Shizuku 进程封装（有超时竞态，见坑 14）
└── res/
    ├── layout/activity_main.xml # 状态卡 / rowManager / 五个按钮 / 日志区
    ├── values/strings.xml
    ├── values/colors.xml / themes.xml
    └── drawable/*.xml           # 圆角背景、按钮描边

仓库根目录
├── README.md          # 面向用户（19.2 KB）
├── AI-GUIDE.md        # 面向 AI 的排查手册（17.2 KB，偏「故障判据」）
├── AI-HANDOFF.md      # 本文件（接手上下文）
├── CHANGELOG.md       # 全量版本史（55.3 KB，v1.0.0 → v1.2.10）
├── NOTICE             # 上游归属与许可证
├── SECURITY.md
├── logs/              # 调试日志归档（.gitignore 已忽略，不入库）
└── docs/screenshots/
```

### assets 校验值（改动前先对照）

```text
ab4e76d2743021d66fb9b017e36b8502c22ffb95af97a1be037530ce4b77caa1  pk64560
ae31362e4cc37066045b175d8ea527f89b5fdf00c942a595192fc0483960b09a  ptyrun
6fd7bb970ca0fa683d9eaef834de7b0436e8a7db7b6dc31068a9675aa0e117e1  sukisu-prague.ko
d9fb545c4018bd25cbdd22e6016ddc60c0935e9a69166ea693faea3c042aae7c  ksu_load_setup.sh
c1acff13e3214b39c511d3343c4498636f24c63f4589bf0a8acfd1bb3e828ed4  kp_arm.sh
```

---

## 5. 关键常量

```kotlin
// RootController.kt
const val WORK_DIR = "/data/local/tmp/ksu-root"       // :29  设备上的工作目录
private val ASSETS = listOf(                          // :30
    "pk64560", "ptyrun", "kp_arm.sh", "ksu_load_setup.sh", "sukisu-prague.ko"
)
private const val KSUD_MIN_BYTES = 4_000_000L         // :32  用大小切分 ksud 与普通 .so
private const val EXPLOIT_BUDGET_MS = 8 * 60_000L     // :74  exploit 总预算（8 分钟）
private const val KSU_LOAD_WAIT_MS = 240_000L         // :78  注入后等 KSULOAD_END 的上限
private const val SU_VERIFY_TIMEOUT_MS = 4 * 60_000L  // :83  su 轮询上限
private const val SU_VERIFY_INTERVAL_MS = 5_000L      // :84
```

`KSU_MODULE` 环境变量（**由 payload 读取**，上游 `src/exploit-app.c:5285`）：

```kotlin
val shellCmd = "cd $WORK_DIR && KSU_MODULE=/data/local/tmp/.ksu-skip-load " +
    "KSU_LABEL='SukiSU Ultra' ./ptyrun ./pk64560 --run 2>&1"
```

`KSU_MODULE` **故意指向一个不存在的路径**（`.ksu-skip-load`）。原因：98260 的 payload 在 root shell 之前会自己 `finit_module`，但它**只加载模块、不做用户空间安装**（`/data/adb/ksu/bin/su` 与 `/system/bin/su` 都由 ksud 的 late-load 创建）。让它的读取失败（日志里是 `KSU_LOAD_FAIL stage=read errno=2`，不在 fatalGate 里），再把「加载 + 安装」一起交给 `ksu_load_setup.sh` 的 `late-load`。

> v1.2.6 之前指向的是真实的 `kernelsu-prague.ko`，会出现「模块已加载、su 永远不出现」。改这段时不要退回旧写法。

---

## 6. payload（`assets/pk64560`）—— 最重要的一节

### 6.1 它是谁

- 来源：GitHub `ChaYeWuu/prague-CVE-2026-98260-OS4.0`，取 `payload/libexploit.so` **原样拷贝**。
- **不是本仓库的源码**。本仓库没有任何 C 源码能重建它；要改只能回上游改 `src/exploit-app.c`（6365 行）重新编译。
- 格式：`ELF e_type=2`（ET_EXEC）、machine 183（AArch64）、**无 PT_INTERP**（静态链接，可直接 exec）。
- 大小 2,296,288 B，sha256 `ab4e76d2743021d66fb9b017e36b8502c22ffb95af97a1be037530ce4b77caa1`。

### 6.2 漏洞原理（排查时会用到）

`begin_new_exec()` 的执行顺序：

```
point_of_no_return = true
  → de_thread(me)                    ← leader 的 struct pid 从这里开始从 PIDTYPE_PID 桶里被清空
  → exec_mmap(bprm->mm)              ← 这里可能失败
  → if (retval) goto out
  → posix_cpu_timers_exit(me)        ← 清理在这里，太晚了
  → exit_itimers(me)
```

`de_thread()` 把 leader 的 `struct pid` 摘掉之后、`posix_cpu_timers_exit()` 之前，如果 `exec_mmap()` 失败提前返回，那么**进程级 POSIX CPU timer 的节点还挂在红黑树上，但 `k_itimer` 已经被释放了** —— 典型的 UAF。

之后任何一次 `timerqueue_del` → `rb_erase_cached` → `rb_next(node)` 都会读 `node->rb_right`，而那个位置（对象 +0x80）已经是 SLUB 的 freepointer，于是跳到垃圾地址 panic。

### 6.3 exploit 的六层（日志里的关键标记）

| 层 | 成功标记 | 失败标记 |
|---|---|---|
| 触发层（98260） | `R98260_GATE ... blocked=1 state=D` | `blocked=0 ... reason=exec_passed` |
| stage0（受控写） | `STAGE0_GATE_PASS slide=0x...` | `STAGE0_MISS_CLEAN` / `BOOTID_WRITE_MISS` |
| cross-cache | `CROSSCACHE_KS leaked=0x...` | `CROSSCACHE_...FAIL` |
| misc bridge | `MISC_BRIDGE_RW_PASS fd=...` | `BRIDGE_VALIDATE fd=-1` |
| 物理读写 | `PIPE_CANONICAL_PASS` / `PHYS_LAYOUT_PASS` | `PHYS_PROBE_FAIL stage=...` |
| cred 覆写 | `STAGE8_CHILD_USERLAND_PASS uid=0 caps=0x1ffffffffff` | `STAGE8_...FAIL` |
| KernelSU | `KSU_FINIT_MODULE result=0` | `KSU_LOAD_FAIL stage=...` |

**判断成败只看 `su -c id`。** 任何一层的「PASS」都不代表最后能拿到 root —— 这是本项目最容易犯的错，历史上因为只看某一层就把假绿当成功，浪费过好几天。

### 6.4 可用参数

```
--preflight     只读体检，不改内核（安全，随便跑）
--run           完整跑一遍
--stageb        只跑触发层，不写内核（调触发器时用）
--stage0only / --bridgeonly / --pipeonly / --physonly
--probe-task    打印目标进程的 task_struct 快照
--exec-child    内部用，不要手动调
```

### 6.5 环境变量

| 变量 | 作用 | 默认 |
|---|---|---|
| `KSU_MODULE` | ko 的路径 | `/data/local/tmp/kernelsu-prague.ko` |
| `KSU_LABEL` | 日志里显示的模块名 | `KernelSU` |
| `PRAGUE_NO_SHELL` | 设 1 则 root child 不启 `sh -i`，直接 `_exit(0)` | 未设 |

> **`PRAGUE_NO_SHELL=1` 会让 root shell 消失**，之后没办法通过它执行 `ksud late-load`。本 App **不设**这个变量。

---

## 7. 踩过的坑（按重要性排序，全部是真实踩过的）

### 坑 1：`adb push` 无 fsync，panic 后 payload 变成等长全 NUL ★★★★★

**现象**：App 点下去，`[4/5]` 之后一行 exploit 输出都没有，直接跳到「未捕获到 ROOT_CHILD_HOLD_PASS」。手工跑 `--preflight` 也零输出 rc=0。
**原因**：`adb push` 写文件没有 fsync，设备 panic 时 ext4 `data=ordered` 丢数据 → **文件大小保留、内容全 0**。
**检查**：`od -An -tx1 -N16 /data/local/tmp/ksu-root/pk64560`，全是 `00` 就是中招。
**修复**：`ensureFiles()` 已有 sha256 双校验（`assetSha256()` + `statHashes()`），大小对但哈希不对会重写。

### 坑 2：`run.log` 无 fsync，panic 后内容全 NUL ★★★★★

**现象**：`run.log` 大小正常（几 KB）但 `od -c` 从第 0 字节就是 `\0`。
**原因**：`File.appendText()` 只 `close()`，数据进 page cache 无 fsync。
**修复**：`MainActivity.appendLog()`（:140）已改成 `FileOutputStream(..., true).use { write; flush; fd.sync() }`。**改日志代码时不要退回 appendText。**

### 坑 3：`reader.readLine()` 阻塞导致所有超时失效 ★★★★

**现象**：exploit 进 root child 后不再回传输出，App 界面卡住几分钟，8 分钟预算和 4 分钟 su 超时全部不生效。
**原因**：`readLine()` 阻塞时循环体里的 `System.currentTimeMillis() < deadline` 永远轮不到。
**修复**：已改成独立线程读 + `LinkedBlockingQueue` + `poll(500ms)` 轮询（`runExploit`:736）。**不要改回同步 readLine。**

### 坑 4：`shell_su_adb_only` 导致 su 显示「找不到」★★★★★

**现象**：`su -c id` 报 `sh: su: inaccessible or not found`，但 `/system/bin/su` 明明存在；而 `adb shell` 里跑同样的命令却成功。
**原因**：KernelSU/SukiSU 的 feature ID=6 `shell_su_adb_only` 只放行**由 adbd 或 ksu 域派生**的进程。App → Shizuku → `shizuku_server`（`ppid=1`，被 init 接管）不在放行范围，`su` 的 exec 直接被拦。
**这是本项目最坑的一次假绿**：所有 adb 端验证都通过，只有 App 这条链失败。
**修复**：`ksu_load_setup.sh` 里 `"$DIR/ksud" feature set shell_su_adb_only 0`。**任何「su 存在但调不通」的排查，第一件事就是查这个 feature。**

> 2026-11-24 观察：SukiSU 41100 上 `ksud feature list` 曾把 ID=6 报成 `[NOT_SUPPORTED]`，但 `su` 链路正常 —— 不能据此认为「这版默认不启用该限制」。
>
> 2026-12-15 复验（OS4.0.7.0 / 同样 SukiSU 41100）：`shell_su_adb_only (ID=6)` 明确显示 `[ENABLED]`，`ksud feature set shell_su_adb_only 0` 返回 `feature_rc=0`，随后 App 链路立刻可 `su`。**这条限制在 4.0.7.0 上是真实生效的，脚本里这一步不能删。** 两次观察的差异说明该 feature 状态会随系统/KS 安装状态变化，每次都要以 `feature list` 实际输出为准。

### 坑 5：`ksud` 在 APK 里的文件名会变 ★★★★

- KernelSU：`lib/arm64/libksud.so`（4,990,848 B）
- SukiSU v4.3.0-r1：`lib/arm64/libfdbqiupsrx.so`（6,102,016 B）
- SukiSU v4.3.0-r2：`lib/arm64/libtqqfthevwb.so`（6,102,016 B）
- SukiSU v4.3.0 / 41100：6,093,280 B

**不要硬编码文件名**。`resolveKsudLib()`（:587）先试偏好名，失败就扫 `lib/arm64/*.so` 里 ≥4 MB 的那个。

### 坑 6：patch 脚本「断言失败但 BUILD OK」★★★★

**现象**：改了 C 源码，`./gradlew assembleDebug` 成功，但 sha256 和改之前一模一样 —— patch 根本没写进去。
**原因**：python patch 脚本里 `assert` 在 `open().write()` 之前抛异常，文件没写；而构建只是重新编译了旧文件。
**教训**：**每次 patch 后必须校验 sha256 变了**。

### 坑 7：`FAKE_CPU_TIMER_STRIDE` 与 `k_itimer` 大小必须匹配 ★★★★

- prague 6.12：`struct k_itimer` = **256 B**（0x100），`FAKE_CPU_TIMER_SLOTS` = 32
- sheng 5.15：`struct k_itimer` = **264 B**（0x108），`FAKE_CPU_TIMER_SLOTS` = 31

用错 stride 会让每个槽位错位 8 字节，伪造的 `rb_right` 落到垃圾上，stage0 即使命中也只会 `ORDER1_RECLAIM_GATE changed_nodes=0`。

**怎么查**：`/proc/slabinfo` 里 `posix_timers_cache <active> <total> <objsize> <objs_per_slab> <order>`，第 4 列就是。

### 坑 8：`slab_drain` 的判据不能只看 total ★★★★

`active < limit && total < limit` 不够。历史上出现过 `active=726 / total=832`（87% 占用）也通过、随后 panic 的情况 —— total 掉下来只说明 slab 页数少了，**不能说明那些页真的被 discard 过**。

真正的区分力在 `active`：成功约 68%（`547/800`、`579/768`），失败 87%（`726/832`）。所以 `slab_drain_active_limit = 640` 必须保留。

### 坑 9：`ATTEMPT_DEFER` 会留下僵尸 victim，锁屏后必重启 ★★★★

**现象**：root 成功后不锁屏没事，锁屏十几分钟必重启。v1.1.7 没有，v1.1.10 开始有。
**原因**：DEFER 路径故意不 reap victim，让它停在 `pause()` 上挂着 32 个悬空 timer 节点。attempt 次数从 1 涨到 6 后，5 次 DEFER 各留一个 → 锁屏进 doze 时 OOM killer 杀掉 → `cleanup_timerqueue` 踩 freepointer → panic。
**修复**：移植了上游的 `retire_victims_safe()`，在 DEFER / LANE_INVALID 前先 `kill` 全部 victim → `drain_timer_freelist()` 占位 → 只有 drained 才 `waitpid`。
**注意**：这个修复在 v1.1.15 里，但 **v1.2.x 换成了 KAIROS 的二进制 payload，那段代码在 v1.2.x 里不存在**。KAIROS 自己的实现已包含类似逻辑。

### 坑 10：loadavg 在这台机器上完全不可信 ★★★

`/proc/loadavg` 长期 19–21，但同一时刻 `top` 是 `757% idle`、`procs_running 1`、`/proc/pressure/cpu` 全 0 —— 被 D 状态进程污染。
**任何用 loadavg 判断「系统忙不忙」的代码都是错的。** 用户为此纠正过两次。

### 坑 11：`adb reconnect` 会让设备消失更久 ★★

小米设备掉线时不要用 `adb reconnect`，会彻底消失。用 `adb kill-server; adb start-server`。另外 `adb reboot` 之后小米默认 USB 模式是「仅充电」，需要手动切回「传输文件」才能恢复 adb。

### 坑 12：Android 11+ 包可见性 ★★★

`targetSdk = 34` 时，不声明 `<queries>` 就看别的包（v1.2.10 已修）：

```xml
<queries>
    <package android:name="com.sukisu.ultra" />
    <package android:name="me.weishu.kernelsu" />
</queries>
```

不加的话 `packageManager.getPackageInfo("com.sukisu.ultra", 0)` 抛 `NameNotFoundException`，成功弹窗误报「没找到已安装的管理器」。**但 `pm path`（走 Shizuku/shell）不受这个限制** —— 两处判断不一致时先怀疑这里。

### 坑 13：SukiSU 的主 Activity 没有 `CATEGORY_LAUNCHER` ★★

`getLaunchIntentForPackage("com.sukisu.ultra")` 返回 `null`，不能用它判断「装没装」——用 `getPackageInfo()`。打开管理器时若为 null，退回：

```kotlin
Intent(Intent.ACTION_MAIN).setPackage(pkg).addCategory(Intent.CATEGORY_DEFAULT)
```

### 坑 14：`ShizukuHelper.exec()` 超时后读 `out` 有竞态 ★★

`tOut.join(timeoutSec * 1000)` 返回后如果读线程还在跑，紧接着 `out.toString()` 会在另一个线程还在写 `ByteArrayOutputStream` 时读它 —— **超时路径下拿到半截数据**。
**对策**：调用方按「输出可能不完整」处理；`kp_arm.sh` 那个 300 秒循环配 40 秒 timeout 的 bug 就是这么来的（脚本已废弃）。

### 坑 15：KAIROS payload 里 `armed=0` 是假象 ★★

`R98260_LANE ... timers=0 armed=0` —— 这个字段是 fork 之后的**普通全局变量**，父子进程不共享，父进程读到的自己那份永远是 0。**不要据此判断 timer 没建**；看 `blocked=1` 和 `state=D`。

### 坑 16：`ksud late-load` 与 `finit_module` 不能都做 ★★★

98260 的 payload 自己会 `finit_module`（用 `KSU_MODULE` 指定的 ko）。如果之后再跑 `ksud late-load`，同名模块会 `File exists (os error 17)`。
`ksu_load_setup.sh` 的逻辑是：先 `grep -qi kernelsu /proc/modules`，**已加载就跳过 late-load**，只在「模块没加载」时 fallback。

### 坑 17：`/system/bin/su` 是 LKM 起来之后才 install 的 ★★★

会晚几秒到几分钟才出现。只查一次会把成功判成失败，必须轮询（当前 4 分钟上限 / 5 秒间隔）。

### 坑 18：`su` 存在性判断不能用 `ls ... | grep` ★★

`ls /system/bin/su` 在文件不存在时输出的错误信息里也包含 `/system/bin/su`，`contains()` 恒真。要用 `[ -e /system/bin/su ] && echo SU_EXISTS || echo SU_MISSING`。

---

## 8. 日志与排查

### 8.1 日志在哪

- App 内「日志」区显示内存缓冲 `logBuf`，重启 App 会清空。
- 落盘在 `/data/data/com.ksuroot.app/files/run.log`：

```bash
MSYS_NO_PATHCONV=1 adb shell "run-as com.ksuroot.app cat files/run.log" > backup.log
```

- 每次点「开启 root」都会清空旧日志 —— **要留证据就先导出**。
- `logs/` 目录（不入库）里存过历史样本：
  - `run-406-app-bridge-panic.log` —— App 在 bridge 层耗尽重试后 panic 的那次
  - `run-406-manual-rootchild-ok.log` —— 手工 adb 跑出 `ROOT_CHILD_HOLD_PASS uid=0` 的那次

### 8.2 快速判据表

| 日志 | 含义 | 该干什么 |
|---|---|---|
| `TARGET_PROFILE_GATE_FAIL` | 指纹/机型不匹配 | 确认设备型号；不要改 gate 绕过 |
| `SLAB_BASELINE ... hint=reboot` | 开机后 slab 已经脏了 | 重启设备 |
| `R98260_GATE ... blocked=0 ... exec_passed` | 触发层没卡住 | 换 CPU 对 / 重试；这是概率问题 |
| `ORDER1_RECLAIM_GATE changed_nodes=0` | 跨缓存没抢到页 | 看 `SLAB_SLICE_KEEP/DROP`；检查 stride |
| `MISC_BRIDGE_RW_PASS` 之后失败 | 物理读写层 | 看 `PHYS_PROBE_FAIL stage=...` |
| `STAGE8_CHILD_USERLAND_PASS uid=0` 之后失败 | 加载模块/装 su 阶段 | 看 `KSU_LOAD_FAIL stage=...` |
| `KSU_FINIT_MODULE result=0` 但 `su` 不通 | 模块在、用户态没装好 | 查 `shell_su_adb_only`；查 `/system/bin/su` 时间戳 |
| `BRIDGE_TARGET_INVALID` | 传给 bridge 的地址不合法 | 只在偏移算错时出现；prague 正常路径不该有 |
| `BRIDGE_RESET_FAIL errno=29` | ESPIPE，拿到的是真实 uhid | **设计内分支**；连续多次且 `fd=-1` 说明还没抢到伪造对象（4.0.6.0 上要 8～43 次，4.0.7.0 实测 8 次） |
| `ls /system/bin/su: No such file` 但 `su -c id` 成功 | 4.0.7.0 上等待窗口（120s）内该文件未出现，关掉 `shell_su_adb_only` 后 `su` 已可用 | **以 `su -c id` 为准**，不要凭文件存在性判失败（见 §9.2） |
| `PIPE_CACHE_GATE ... ok=0` → `RESULT_FAIL code=12 stage=pipe_cache_gate` | carrier 页没被 kmalloc-8k 取走；内核已复原（`dirty=0`） | **不要重启，直接再点一次** |
| `SLAB_BASELINE active=800 total=960` | 基线被上一次残留的 root child 污染 | 重启设备再跑 |
| `KERNEL_STATE_RESTORE_PASS dirty=0` | 内核没被改坏 | 可以安全重试 |

### 8.3 手工验证（不经过 App）

```bash
MSYS_NO_PATHCONV=1 adb shell "cd /data/local/tmp/ksu-root && ./pk64560 --preflight"   # 只读体检
MSYS_NO_PATHCONV=1 adb shell "cd /data/local/tmp/ksu-root && ./pk64560 --stageb"      # 只跑触发层
MSYS_NO_PATHCONV=1 adb shell "su -c id"                                               # 最终判据
MSYS_NO_PATHCONV=1 adb shell "grep -i kernelsu /proc/modules"
MSYS_NO_PATHCONV=1 adb shell "getenforce"
MSYS_NO_PATHCONV=1 adb shell "su -c 'ls -lZ /system/bin/su'"
MSYS_NO_PATHCONV=1 adb shell "/data/local/tmp/ksu-root/ksud feature list"
```

---

## 9. 当前状态（2026-12-15）

| 项 | 状态 |
|---|---|
| 源码版本 | **versionCode 42 / versionName 1.2.10** |
| 最新 commit | 2026-12-15：记录 OS4.0.7.0 真机验证（`git log -1`） |
| 工作区 | 干净，无未提交改动 |
| 线上 release | **v1.2.10**（release id `456632250`，tag `v1.2.10`，`draft=false`） |
| 发布物 | `ksu-root-v1.2.10-debug.apk`，8,832,384 B，sha256 `ded6907c165c99b791ebef1a38371bd2e034ab115ec5b1de70cb27283213556b` |
| 设备系统 | **OS4.0.7.0.XAACNXM**（2026-12-15 从 4.0.6.0 走 OTA 上来） |
| 设备装机版本 | versionCode 42，与线上一致 |

### 9.1 OS4.0.7.0 适配结论：内核仍没变，一次通过

**4.0.5.0 / 4.0.6.0 / 4.0.7.0 是同一个内核二进制。** 4.0.7.0 的官方 full OTA（`prague-ota_full-OS4.0.7.0.XAACNXM-user-17.0-0458193b60.zip`，8,983,850,738 B，post-build `17OS4.0.261118.174128654.MTPECN.S`，安全补丁 2026-11-01）只拉 zip 中央目录 + payload 头 + boot 分区数据（约 16 MB）解出 `boot.img`，其 sha256 `8b5728166a4ba2ca2de621db4fd2e3e19ea6967e2e6be409488e6b098c45f225` 与 payload manifest 一致，内核 banner：

```text
Linux version 6.12.69-android16-6-g586bfab1b9c5-abogki536749445-4k
  (kleaf@build-host) (Android (14043575, +pgo, +bolt, +lto, +mlgo, ...))
  #1 SMP PREEMPT Mon Jul 20 18:34:35 UTC 2026
```

SCM hash `g586bfab1b9c5`、kleaf build id `abogki536749445`、编译时间 2026-07-20 —— 与 4.0.5.0 / 4.0.6.0 完全一致。同一个 build id 不可能对应两份二进制，**小米没重编内核，CVE-2026-98260 在 4.0.7.0 上依然存在**。

payload 的三个 gate 照常放行：`TARGET_PROFILE_GATE_PASS profile=prague-os4.x-98260`（指纹前缀 `Redmi/prague/prague:`，不含小版本号），App 侧也没有系统版本硬编码。

> 取证技巧：小米 images 包支持 HTTP Range。4.0.6.0 的包里 `boot.img`（64 MB）排在第六个成员，只拉前 32 MB 就能完整提取；而 4.0.5.0 的包把它排在 11.5 GB 的 `super.img` **之后**，没做逐字节对比（要拖 14.2 GB）。
>
> 4.0.7.0 的 full OTA zip 里 `payload.bin` 位于 zip 偏移 5146，`payload_metadata.bin` 长 328344（头 24 + manifest 328053 + 签名 267）。InstallOperation 的 `data_offset` **相对 payload 数据区**（metadata 之后），所以 zip 内偏移 = `5146 + 328344 + data_offset`。boot 分区的 op 位于 payload 偏移 10,266,356–25,885,790，只需下载约 15.6 MB。
>
> 判断内核有没有变，**最硬的字段是 `#1 SMP PREEMPT <日期>`** —— 它编在 vmlinux 里，同一二进制必然同一时间戳。

### 9.2 已真机验证可用的链路

- **2026-12-15 / OS4.0.7.0**：App **第一次点击就成功**，无 panic。`su -c id` = `uid=0(root) ... context=u:r:ksu:s0`；`SLAB_BASELINE active=256 total=256`；bridge `BRIDGE_RESET_FAIL` 8 次后命中；`PIPE_CACHE_GATE ... ok=1`；`kernelsu 536576 0 - Live (O)`；ksud 4.3.0 / version 41100 / `runtime_mode: late-load`；`shell_su_adb_only (ID=6)` 初始 `[ENABLED]`，`feature set ... 0` 返回 `feature_rc=0`。日志存档 `logs/run-407-app-root-ok.log`（`.gitignore` 忽略，不入库）。
  - **注意 su 判据**：`ksu_load_setup.sh` 的 120 秒等待窗口内 `/system/bin/su` 一直未出现（`ls: /system/bin/su: No such file or directory`），脚本超时后关掉 `shell_su_adb_only`，随后 App `[5/5]` 立刻验证到 `su -c id` 成功（等待 0 秒）。所以「`/system/bin/su` 存在」不是可靠的就绪信号，**唯一判据仍是 `su -c id`**。
- **2026-11-24 / OS4.0.6.0**：App 点击第二次跑通。`su -c id` = `uid=0 context=u:r:ksu:s0`、`kernelsu 536576 1 - Live (O)`、`/system/bin/su` 存在（6093280 B）、`Enforcing`、SukiSU 显示 19 个超级用户。第一次点击失败（`pipe_cache_gate`，干净退出，没重启）。
- v1.2.6（KAIROS 98260 payload + 修 `KSU_MODULE` 时序）→ 4.0.5.0 上一次跑通、零 panic。
- v1.1.7（64560 时代）也验证过，那是完全不同的 payload，别拿它的日志当参考。

### 9.3 4.0.6.0 / 4.0.7.0 上的失败模式（重要）

**① bridge 抢 uhid 的重试成本明显变高。** 4.0.5.0 时代 `BRIDGE_RESET_FAIL` 失败 3 次、第 4 次就抢到；4.0.6.0 实测要 8～43 次；4.0.7.0 首次实测 8 次命中（偏下限）。抢不到时会 panic 或卡在下一层。

**② `pipe_cache_gate` 失败是干净的，直接重试即可。**

```text
PIPE_CACHE_GATE ... ok=0
PIPE_CACHE_GATE_RETRY
KERNEL_STATE_RESTORE_PASS dirty=0
RESULT_FAIL code=12 stage=pipe_cache_gate restart=0
```

payload 自己会说「重新执行提权即可」。这种情况**不要重启设备**，再点一次就行。实证：2026-11-24 就是第一次 `code=12` 干净失败、第二次直接成功。

**③ 残留的 root child 会污染下一次的基线。** 手工跑成功但后台进程没退干净时，下一次 `SLAB_BASELINE` 会从 `256/256` 涨到 `800/960`，之后大概率在 `STAGE0_DIRTY_ARM` 就 panic。**不用它了就重启一次再跑。**

**④ 失败不一定 panic。** 实测 6 次里 3 次 panic、3 次干净退出。「重启了」不能当作「一定崩在某层」的证据，要看 `run.log` 断在哪。

### 9.4 已知未验证 / 待办

1. ~~v1.2.10 的 `<queries>` 修复在成功弹窗上的效果~~ —— **已验证**（2026-11-24）：成功那次之后 SukiSU Ultra 被正常拉起并显示 `工作中 / LKM / 越狱模式 / 19 个超级用户`，误报消失。
2. **KAIROS payload 的源码可审计性** —— 它是预编译二进制，无法逐行审。要长期维护应该 fork 上游自己编译。
3. **6.12.69 以外的内核** —— 不支持，不要加 profile 硬套（绝对地址，换个内核就全错）。
4. **bridge 命中率下降的原因** —— 4.0.6.0 上从 4 次涨到 8～43 次，内核没变，所以是用户空间的内存/时序差异。没查到底，属于上游 payload 范畴。
5. **`shell_su_adb_only` 状态会随版本变化** —— 2026-11-24（4.0.6.0）曾报 `[NOT_SUPPORTED]`，2026-12-15（4.0.7.0）则是 `[ENABLED]` 且必须 `feature set ... 0` 才通（见坑 4 备注）。每次以 `feature list` 实际输出为准。
6. **`ksu_load_setup.sh` 的 `/system/bin/su` 等待可优化（候选，未改）** —— 4.0.7.0 日志里 120s 全花在等这个文件上，文件始终没出现，超时后关 `shell_su_adb_only` 才立即可用。可考虑在 `late-load` 成功后直接关 feature、改用 `su -c id` 轮询，能省最多 2 分钟。改脚本会改变 `ksu_load_setup.sh` 的 sha256（见 §4 校验值），要同步更新并重新打包。

### 9.5 软重启：不丢 root 的重启方式

Zygisk Next 这类模块要「重启」才装载，但普通重启会把 LKM 丢掉（临时 root 的本质）。这时用**软重启** —— 只重启 zygote / system_server，内核和已加载模块都不动：

```bash
MSYS_NO_PATHCONV=1 adb shell 'su -c "setprop ctl.restart zygote"'
```

结果：所有 App 被重新拉起、Zygisk 装载完成，而 `kernelsu` 仍在 `/proc/modules` 里、`su` 继续可用。前提是当前已经拿到 root。

> 交付给最终用户时，这条应该写进 README 的常见问题：装完 Zygisk 类模块提示需要重启时，**不要真的重启手机**。

---

## 10. 禁忌（不要做的事）

1. **不要把 `assets/pk64560` 换成别的机型的版本**。它是 6.12.69 专用；换到 5.15 上会 `TARGET_PROFILE_GATE_FAIL`（这是好事）；强改 gate 会写坏内核内存。
2. **不要用 `loadavg` 判断能不能跑**。见坑 10。
3. **不要在 `run.log` 里找上一次失败的记录**。每次点击都清空。
4. **不要相信任何中间层的「PASS」**。唯一判据是 `su -c id`。
5. **不要改 `slab_drain_active_limit` 为 0**。会把 87% 占用放进来，直接 panic。
6. **不要在没有备份的情况下改 `app/src/main/assets/*`**。二进制坏了没法从源码重建。
7. **不要让 `ksud late-load` 和 payload 自带的 `finit_module` 同时跑**。见坑 16。
8. **不要用 `adb reconnect`**。见坑 11。
9. **不要留着上一次的 root child 就再跑一次**。它挂着的 timer 会把基线从 `256/256` 污染到 `800/960`。
10. **不要把 `pipe_cache_gate` 的失败当成「必须重启」**。它是干净失败，再点一次即可。
11. **不要在 Git Bash 里省掉 `MSYS_NO_PATHCONV=1`**。`/data/local/tmp` 会被路径转换毁掉。

---

## 11. 上游与许可证

| 项 | 值 |
|---|---|
| payload 上游 | [`ChaYeWuu/prague-CVE-2026-98260-OS4.0`](https://github.com/ChaYeWuu/prague-CVE-2026-98260-OS4.0) |
| 上一代（v1.0.x–v1.1.x） | `ChaYeWuu/prague-CVE-2026-64560-OS4.0` |
| 本仓库 | `wanwuzhishi/ksu-root`，Apache-2.0 |
| CVE-2026-98260 | `exec: Cleanup POSIX timers right after de_thread()`，影响 ≤ 7.3-rc3，CWE-825 / CWE-416，CVSS 3.1 = 7.8 |
| CVE-2026-64560 | `posix-cpu-timers: Prevent UAF caused by non-leader exec() race`，CWE-362，CVSS 3.1 = 7.8 |

上游修复 commit：`920f893f735e92ba3a1cd9256899a186b161928d`（64560）；98260 对应 commit 见 `linux-cve-announce` 2026-10 的公告。

---

## 12. 快速自检清单（接手第一天先跑一遍）

```bash
# 1. 设备在不在
adb devices -l

# 2. 系统与内核（内核串必须一字不差）
MSYS_NO_PATHCONV=1 adb shell "uname -r; grep -m1 'Linux version' /proc/version; getprop ro.build.fingerprint"

# 3. 当前 root 状态
MSYS_NO_PATHCONV=1 adb shell "su -c id" 2>&1
MSYS_NO_PATHCONV=1 adb shell "grep -i kernelsu /proc/modules" 2>&1

# 4. 工作目录里的东西对不对
MSYS_NO_PATHCONV=1 adb shell "ls -l /data/local/tmp/ksu-root"
MSYS_NO_PATHCONV=1 adb shell "sha256sum /data/local/tmp/ksu-root/pk64560"

# 5. payload 能不能跑（只读，安全）
MSYS_NO_PATHCONV=1 adb shell "cd /data/local/tmp/ksu-root && ./pk64560 --preflight"

# 6. App 版本
adb shell dumpsys package com.ksuroot.app | grep -E "versionCode|versionName" | head -2

# 7. 本地代码状态
git log --oneline -3 && git status --short
```

**排错顺序**：

1. 第 5 步输出全空但 rc=0 → 先查 `od -An -tx1 -N16` 是不是全 0（坑 1）。
2. `--preflight` 里 `SLAB_BASELINE` 不是 `256/256` → 重启（§8.2）。
3. `[4/5]` 卡住不动 → 看 `run.log` 最后一行是什么层，对照 §6.3 / §8.2。
4. 一切正常但 `su` 报「找不到」→ 先查 `shell_su_adb_only`（坑 4）。

---

## 13. 给接手者的一句话

这个项目的核心不是代码，是**对不确定性的耐心**：exploit 是概率性的，同一份二进制在同一天能成功也能 panic。所以看日志、按层判断、别把「某一层 PASS」当成功，比写代码重要得多。
