# SVBox 内部版本日志（研发跟踪版）

> 本文档面向项目内部研发维护，记录各版本核心变更、关键缺陷根因与验证状态。面向应用市场/最终用户的精简日志请见 [CHANGELOG_RELEASE.md](CHANGELOG_RELEASE.md)。

---

## [0.2.6] (`1000206`) — 2026-12-30（修复微信等应用因 Bionic APEX 软链物化导致 `dlopen("/system/lib64/libc.so")` 返回 NULL 无限 `SIGABRT`）

### 1. 根因实锤定位
- **现象**：微信（`com.tencent.mm` `8.0.81`）在启动 `LoadNormsgJNIService` 加载 `libwechatnormsg.so` 时每 ~0.7 秒发生一次 `SIGABRT`（`Signal 6 / SI_QUEUE`，`__NR_rt_tgsigqueueinfo`）并被 Android `ActivityManager` 循环重启。
- **定位**：在目标容器内通过 `LD_PRELOAD` + 最小 JNI Harness 实测拦截 `JNI_OnLoad`，捕获到精确崩溃调用链 `JNI_OnLoad (+0x403dc)` → `+0x280d4` → `+0xaf372c (bl abort@plt)`，其前置调用为 `dlopen("/system/lib64/libc.so", RTLD_NOW) -> 0x0`。
- **根因**：鸿蒙沙箱 SELinux 拒绝 `symlink(2)` / `link(2)`，固件解压阶段将 Android 14 `/system/lib64/{libc,libdl,libm,libdl_android}.so` 物化为独立普通文件副本（inode 与 `/apex/com.android.runtime/lib64/bionic/*.so` 不同）。当应用按绝对路径 `dlopen("/system/lib64/libc.so", RTLD_NOW)` 时，Android 14 `linker64` 发现该文件规范路径与 `(dev, ino)` 均不同于已加载的 APEX Bionic，拒绝加载并返回 `NULL`，触发微信保护库主动 `abort()`。

### 2. 修复方案与实机验证
- `hap/entry/src/main/cpp/android_runtime.cpp`：新增 `RestoreBionicVirtualSymlinks()`，在每次容器启动完成 `ForgetOwnerDbTree` 清理之后、`linkerconfig` 与系统服务启动之前调用；当检测到 `rootfs_` 中的 Bionic 库非真实软链时，在可写上层 `rootUpper_` 下写入指向 `/apex/com.android.runtime/lib{64,}/bionic/<name>` 的虚拟软链文件（绕过 `svbox` 对只读 `--lower` 层的 `vfs_ro_readlink` `-EINVAL` 负缓存），并在 `owner.db` 中通过 seqlock 标记 `kOwnerUsed | kOwnerSymlink`，同时清理新建 `rootUpper_/system*` 目录可能复用的宿主机过期 inode 归属记录。
- **本机 `HAD-W32`（`inst_1796530423378_2`）全链路冷启动验证 PASS**：
  - `ls -la /system/lib64/{libc,libdl,libm,libdl_android}.so` 自动呈 `lrwxrwxrwx -> /apex/com.android.runtime/lib64/bionic/*`，`readlink -f /system/lib64/libc.so` 与 `stat -L` inode（`316469`）完全一致；
  - 微信冷启动 `com.tencent.mm/.ui.LauncherUI` 耗时 `1026 ms`，正常进入 `WelcomeActivity`（`mResumed=true`），主进程/`:push`/`:sandbox` 全部存活，10 秒观察期 **0 新增 NativeCrash**，`faultlogger` 0 崩溃。
- **`0.2.6` 未签名发布包产物**：
  - `svbox-Android-phone-native-0.2.6-1000206-unsigned.hap`（`19,302,478 B`，SHA-256: `6bfc2667f8096663f9f3e1b4a4e257e9a0521189c47f7c16f2665b40c1a3c81b`）
  - `svbox-Android-pc-tablet-0.2.6-1000206-unsigned.hap`（`19,304,131 B`，SHA-256: `6964560069f71a31a7cc84d3e7965c157780f8694c0c82aad1ad415b00188d9a`）

---

## [0.2.5] (`1000205`) — 2026-12-30（音频降帧回归修复 + 真实硬件传感器/GPS 透传 + 手机端悬浮球/剪贴板 ACL/温和后台保活升级）

### 1. 0.2.4 游戏掉帧回归根因与修复（60 FPS → ≤40 FPS）
- **根因**：`0.2.2–0.2.4` 将 `audio_primary_svbox.c` 播放缓冲砍半至 `10ms`（480 帧 / 100Hz），且 `audio_bridge.cpp` 启用了 `AUDIOSTREAM_LATENCY_MODE_FAST`（~5ms / 200Hz 实时音频回调）与 `UserInitiated` QoS，导致高频音频唤醒通过 `svbox` 与 60FPS 游戏渲染 / `gfxstream` 抢占大小核调度。
- **修复**：
  - `audio_hal/audio_primary_svbox.c`：播放缓冲恢复为 `20ms`（960 帧 / 50Hz），`SO_SNDBUF`/`SO_RCVBUF` 回调至 `32768`，`EST_PLAY_LATENCY_MS` `22→36ms`，漂移上限 `30/40→50/60ms`。
  - `ohos_bridge/src/audio_bridge.cpp`：播放端 `EnsureRenderer()` 改用 `kAudioLatencyNormal` 并保持紧凑环形水位（`targetMs=24` / `highMs=52`、`SO_RCVBUF=32768`），`ServerLoop` 与 `HandlePlaybackClient` 线程 QoS 下调为 `Default`，在维持 ~45ms 低延迟前提下消除高频调度争用。

### 2. 四项 P0 核心体验与硬件能力升级
- **真实硬件传感器直通**：新增 `ohos_bridge/{include/ohos_bridge/sensor_proto.h,sensor_bridge.h,src/sensor_bridge.cpp}`（动态加载 `OH_Sensor` NDK，原子分包发送与加锁关闭 FD）与客体 `sensors_hal/svbox-sensors-service`（`/ipc/sensors.sock` 客户端，seqlock 采样缓存、100Hz 限流、`ON_CHANGE` 即时推送、短写恢复），接入 `AndroidRuntime` 生命周期与 `ACCELEROMETER` / `GYROSCOPE` 权限。
- **真实 GPS / 网络定位透传**：新增 `hap/entry/src/main/ets/common/LocationBridgeHelper.ets`（多窗口引用计数 `acquire/release/releaseInstance/refreshIfActive`、过滤 `(0, 0)` 无效坐标）与 `wm_agent/SvboxWmAgent.java` `SET_LOCATION`（优先 Binder `ILocationManager` 注入 `gps` + `network`，回落 `cmd location`），接入 `EmulatorWindowAbility` / `AppWindowAbility` / `EmulatorWindowPage` 及 `APPROXIMATELY_LOCATION` / `LOCATION` 权限。
- **手机端悬浮球、剪贴板 ACL 与温和后台回收**：
  - `EmulatorWindowPage.ets`：悬浮球新增官方 `PasteButton`，拆分「返回设备页（保活）」与「停止设备（二次确认）」，安全避让底部手势导航区（`safeBottomVp`）。
  - `EntryAbility.ets` / `UserDirHelper.ets` / `DeviceSettingsDialog.ets`：手机端冷启动未授权时主动申请 `READ_PASTEBOARD` ACL（不自动跳转设置），设备设置页新增剪贴板与定位权限状态及一键授权入口。
  - `android_runtime.{h,cpp}`：新增 `TrimMemory(bool gentle)`，隐藏宽限期 `20s → 120s`，仅当真实 RSS 超过 `min(2800, max(1536, memLimit*3/4))` MB 时执行 `am kill-all`。

### 3. `0.2.5` 发布包产物与实机验证
- **本机 `HAD-W32` 装机冒烟 PASS**：`BOOT=1`，`dumpsys media.audio_flinger` 确认 `48000 Hz / HAL frame count: 960`（20ms / 50Hz），`/ipc/sensors.sock` 在线，`SET_LOCATION` Binder 注入返回 `{"ok":true,"method":"binder"}` 且 `gps`/`network` 同步更新，`faultlogger` 0 崩溃。
- **FakeLocation 1.5.3 闪退专项排查记录**：通过 `enable_fault_log` 捕获多次 `fault.log`（`libminikin.so` `FontFamily+16 = 0xffffffffffffffb0`、`libhwui.so` `GrGLInterface+6160 = 0x0`、`0x412c5a9090`），并在 `pure_seccomp`（完全关闭内联补丁与 `lazy_exec`）下复现完全一致的 2/5 崩溃，确认非 `svbox` 补丁引擎问题，系旧版 `targetSdkVersion=28` 应用（`libaus.so` 壳 + 多第三方原生 SDK）在 Android 14 + Scudo 下并发启动堆破坏。
- `scripts/build-unified-release-app.py` 全量审计与验签 PASS（0 HSP，`svbox` 纯净度 0 违规）：
  - `svbox-Android-phone-native-0.2.5-1000205-unsigned.hap`（`19,294,714 B`，SHA-256: `8bfe0971369f5a3f2acd6db5cc96e48358a361dfa0a5995cf1125b5be1d627fb`）
  - `svbox-Android-pc-tablet-0.2.5-1000205-unsigned.hap`（`19,296,367 B`，SHA-256: `3b3a0d9d2c08f0f6875b64b6171ab6d9316091de4e31597fa01953009f316f6e`）
  - `svbox-Android-pc-tablet-0.2.5-1000205-release-signed.app`（`19,313,247 B`，SHA-256: `05955f38431e1c9ca0eabec0eec1a74d3f98158e35f1626883a79c40a1fa41fb`）

---

## [0.2.4] (`1000204`) — 2026-12-27（彻底修复 `0.2.1–0.2.3` 返回设备界面/退后台 `>= 1.5s` 后重进画面永久冻死）

### 1. 根因实锤定位（基于用户日志 `svbox-diag-inst_0-1798297991473.txt`）
- **日志证据**：用户使用 `mpv` / `DocumentsUI` 文件管理页面后切回 `设备界面` 超过 20s，再重进模拟器画面（`L2053–L2060` 触发 `PulseGuestRefreshRate`），随后两次下拉通知栏（`L2070` / `L2122`），Android 侧 `InputDispatcher` 正常接收触控、`hwcomposer_ranchu` 正常提交 `#3900` 帧（`L2107`）、`SystemUI` 正常绘制 38 帧（`L2155–L2156`），但设备屏幕上画面完全冻住。
- **100% 必现根因**：
  1. `0.2.1` 引入的 `AndroidRuntime::SetDisplayVisible()` 120ms 解冻延迟存在序列号自取消缺陷：在 `hiddenDurMs >= 1500ms` 后重进 `EmulatorWindowAbility`（或 `AppWindowAbility`），`onNewWant()` / `onForeground()` 连续执行 `daemonSetDisplayVisible(id, slot, true)` + `daemonNotifyWindowActive(id, slot, true)`（其内部再次调用 `SetDisplayVisible(slot, true)`）。第 1 次调用置位 `visibleDisplayMask_`、递增 `displayThawSeq_[slot] = N` 并派发 120ms 解冻线程后返回（此时 `gfxstream` 的 `m_displayVisible` 仍为 `false`）；第 2 次调用（1µs 后）无条件再次将 `displayThawSeq_[slot]` 递增至 `N+1` 后在 `if (!stateChanged && show) return;` 提前返回；120ms 后解冻线程醒来发现 `displayThawSeq_[slot] != N` 自我取消，导致 `visibleDisplayMask_=1` 而 `FrameBuffer::m_displayVisible=false` 永久脱节，所有帧被 `FrameBuffer::postImpl()` 静默丢弃。
  2. **次生竞态一并根治**：旧窗口 `OnSurfaceDestroyed` → `ClearWindow()` 直接置 `st.visible=false` 未清除 `AndroidRuntime` 实际生效掩码；`svbox_gfx_set_window()` 在 `showOpenGLSubwindow()` 之后才同步 `fb->setDisplayVisible()` 且可能漏掉并发 `svbox_gfx_set_visible(1)` 的 `try_to_lock` 重绘；`DisplayVk::postImpl()` 遇连续 `vkAcquireNextImageKHR` `VK_TIMEOUT` 时未触发 Swapchain 重建。

### 2. 修复清单与验证
- `hap/entry/src/main/cpp/android_runtime.{h,cpp}`：新增 `displayVisMu_` + `appliedVisibleMask_` + `displayThawPending_[16]` 状态机；当解冻线程在途时，重复的 `SetDisplayVisible(slot, true)` 不再递增 `displayThawSeq_`；`OnSurfaceDestroyed` / `OnSurfaceChanged` / `SetPaused` / `Start` / `Stop` 全路径同步 `appliedVisibleMask_`，新附着 Surface 支持 `forceImmediate=true` 即时点亮。
- `hap/entry/src/main/cpp/daemon_manager.cpp`：`kCmdAttachSurface` 与 `SurfaceOp::Attach` 调用 `SetDisplayVisible(slot, true, /*forceImmediate=*/true)`。
- `gpu/ohos_host/svbox_gfxstream_capi.cpp`：`svbox_gfx_init` 重置 `st.visible=true`；`svbox_gfx_set_window` 在 `showOpenGLSubwindow` 前后双向同步 `fb->setDisplayVisible()` 并在并发 `false→true` 跃迁时补调 `repaintOpenGLDisplay()`。
- `gpu/third_party/gfxstream/host/vulkan/DisplayVk.{h,cpp}` & `gpu/ohos_host/apply_host_patches.py`：记录 `m_consecutiveAcquireTimeouts`，连续 3 次 `VK_TIMEOUT`/`VK_NOT_READY` 自动返回失败以触发重建 `VkSwapchainKHR`。
- **验证**：C++ 状态机并发回归 5/5 PASS（含隐藏 20s + 5 次连发 `show`、`onForeground` 抢跑旧 `ClearWindow` + 新 `Attach`、10 轮连续 `>=2.5s` 往返）；`libgfxstream_host.so` + 双轨全套发布包构建审计与本机 `HAD-W32` 安装冒烟全通（0 `faultlogger`）。

### 3. `0.2.4` 发布包产物与审计
- `scripts/build-unified-release-app.py` 审计与验签全部 PASS（0 HSP，`svbox` 纯净度 0 违规）：
  - `svbox-Android-phone-native-0.2.4-1000204-unsigned.hap`（`19,262,061 B`，SHA-256: `5a045d57b7b33b8d31c7624c62678524e58153e191be8e0d695db38bb48d9e03`）
  - `svbox-Android-pc-tablet-0.2.4-1000204-unsigned.hap`（`19,263,842 B`，SHA-256: `386855333be8eda0e6137eb4fedde8dd899a9507d7d66d5a7c1a2daab40a714b`）
  - `svbox-Android-pc-tablet-0.2.4-1000204-release-signed.app`（`19,280,725 B`，SHA-256: `618619928f7caa5050cbfe77879226074e136a2d384671145f6871a6cea42477`）

---

## [0.2.3] (`1000203`) — 2026-12-26（根治手机端 `0.2.2` 极易卡死：容器核心锁/信号/`fork` 与 `lazy_exec` 全链路修复 + 音频/相机/剪贴板防阻塞加固）

### 1. 根治 `0.2.2` 手机端高频卡死根因（`svbox` 底层通用修复 + Android 容器配置）
- **根因审计结论**（为何 `0.2.2` 手机端极易卡死，而 PC 相对偶发）：
  1. **核心死锁 #1（`lazy_exec` 缺 `SIGSEGV` 异步信号屏蔽 + 手机端匿名 `mprotect(RW)` 零读窗口）**：`phone-native` 以 `ro_exec_policy=0` 运行，触发 `0.2.1/0.2.2` 默认开启的 `SVBOX_LAZY_EXEC=1`。`integrity.c` 仅在 `hybrid_exec_active()` 时为 `SIGSEGV` 屏蔽异步信号，漏掉 `lazy_exec_active()`，导致 ART GC 暂停信号 `SIGUSR1` 打断正持有 `LAZY_CHUNK_LOADING` 的 `SIGSEGV` 处理线程并引发 AB-BA 死锁；同时鸿蒙手机签名策略拒绝未签名文件映射 RX（`shared_rx_fd=-1`），退化至匿名 `mprotect(RW)` 先置写再拷贝，造成多线程并发执行读到未填零指令而卡死/崩毁。
  2. **核心死锁 #2（7 处进程内裸自旋锁缺信号屏蔽 + 12+ 处负载锁未在 `fork()` 后重置）**：`0.2.1/0.2.2` 新增的 `vfs_cache.c`（`g_upper_lock`）与 `vdev_core.c`、`hook_runtime.c`、`union_view.c`、`net_stack.c`、`sysv_ipc.c`、`async_io.c` 中的进程内自旋锁未屏蔽异步信号；`fork()` 后子进程继承其他线程正持有的锁或奇数序列锁即永久挂死；`broker_clone_finish()` 对子进程调用 `unlock()` 还会错误恢复父线程的 `saved_mask`。
  3. **次生阻塞风险（手机端音频/多摄/剪贴板）**：`audio_bridge.cpp` 在 `ServerLoop()` 接受线程同步调用 `PauseRenderer()` 且未注册焦点中断/错误回调，对 `RUNNING` 状态误调 `OH_AudioRenderer_Flush()`；`camera_bridge.cpp` 在 `BootWorker` 同步枚举多摄设备；`InputBridgeHelper.ets` 在无 `READ_PASTEBOARD` 权限的手机前台直接调用 `sysPb.getData()`。
- **`svbox` 底层通用修复（0 平台硬编码，Purity 检查 PASS）**：
  - `sigsafe_lock.h` 新增 `svbox_sigsafe_lock_reset()`；上述 7 处自旋锁全部替换为异步信号安全 futex 互斥锁（`struct svbox_sigsafe_lock`），并补齐 `vfs_cache` / `vdev_core` / `hook_runtime` / `union_view` / `net_stack` / `sysv_ipc` / `async_io` / `dispatch` / `platform` / `vfs_bridge` / `ro_file_map` / `integrity` / `lazy_exec` 全量 `*_post_fork()` 重置；`broker_clone_finish()` 改为 `svbox_sigsafe_lock_reset()`；`clone_notify.c` 提供统一 `clone_reset_child_locks()` 并在 `clone_notify_finish()` 与 `brk_handle_sigtrap()` 双入口调用。
  - `integrity.c`：`wrapped_fault_sigaction()` 与 `integrity_ensure_fault_signal(11)` 同步覆盖 `lazy_exec_active()`（含 `g_fault_sig11_masked` 升级已包装句柄）。
  - `lazy_exec.c`：使用私有 staging 页 `mmap(RW) → copy → patch → island_flush → RX → mremap(MREMAP_MAYMOVE|MREMAP_FIXED)` 彻底消除零读窗口；栈上 `sites_buf` 由 `1024` 缩至 `256` 防止 `SIGSEGV` 栈溢出；`drive_chunk_ready()` 引入 `sched_yield` + `50µs nanosleep` 防大小核饥饿；`lazy_exec_remove()` 增加 `g_lazy_in_fault` 静默等待防并发 UAF。
- **Android 运行时与宿主桥接加固（`svbox-Android`）**：
  - `hap/entry/src/main/cpp/android_runtime.cpp`：`BaseSvboxArgs()` 显式传入 `-e SVBOX_LAZY_EXEC=0`（Zygote 预加载一次并跨应用 COW 共享，节省手机内存并消除 ART `SIGSEGV` 缺页开销）。
  - `ohos_bridge/{include/ohos_bridge/audio_bridge.h,src/audio_bridge.cpp}`：移除 `ServerLoop()` 阻塞 `PauseRenderer()`，空闲暂停阈值由 `2500ms` 调整为 `5000ms`；动态加载并注册 `OH_AudioRenderer_GetCurrentState`、`SetRendererInterruptCallback`、`SetRendererErrorCallback`；限制 `OH_AudioRenderer_Flush()` 仅在 `PAUSED/STOPPED` 状态调用；增加中断/异常自动重建与 `FAST → NORMAL` 回退。
  - `ohos_bridge/src/camera_bridge.cpp`：`CameraBridge::Start()` 移除同步 `EnsureOhCameraLoaded()` / `EnumerateOhCameras()`，延迟至首次 `LIST/OPEN` 请求时在工作线程异步执行。
  - `hap/entry/src/main/ets/common/InputBridgeHelper.ets`：新增 `canAutoReadHostClipboard()`（仅 PC 或已授 `READ_PASTEBOARD` 权限时前台自动读取），手机端保留 `PasteButton` 显式粘贴与容器→宿主写入。

### 2. 回归测试与本机真机验证
- **`svbox` 压力与全量回归全部 PASS**：
  - 自定义高并发死锁压测：`stress_fork_sig`（8 线程 VFS+mmap+60 并发 `fork`+>1000 次 `SIGUSR1` VFS 重入，`SVBOX_LAZY_EXEC=1/0` 均 PASS）、`stress_lazy_sig`（5×8 线程 2MiB 匿名 RX + 984 次 `SIGUSR1` 并发，0 死锁、0 零读）。
  - 既有回归套件：`test_lazy_brk.py`、`test_shared_vfs_cache.py`、`test_seccomp_emu.py`、`check_mem_fastpath.py`、`test_ns_domain.py`、`test_stub_island_fallback.py`、`test_paths.py`（29 binding + 28 VFS）、`test_vdev_threads.py`（448 attaches / 257 peak）、`test_async_io.py`、`test_union.py`、`test_owners.py`、`test_mounts.py` 全部 PASS。
- **本机 HarmonyOS PC（`HAD-W32`）真机安装与开机冒烟 PASS**：
  - 冷启动 ~17s 进入系统，`sys.boot_completed=1`、`SVBOX_LAZY_EXEC=0`、`SYSTEM_DOCUMENT_MANAGER=com.android.documentsui`、`ICameraProvider/internal/0` 在线（`OH_Camera` NDK 延迟于开机后 `+1.36s` 在工作线程异步加载）、`OHAudio renderer started: 48000 Hz 2 ch fast=1`，`faultlogger` 0 崩溃/0 卡死日志。

### 3. `0.2.3` 发布包产物与审计
- `scripts/build-unified-release-app.py` 审计与验签全部 PASS（0 HSP，`svbox` 纯净度 0 违规，`entry-default` / `entry-phone` / `.app` 全通）：
  - `svbox-Android-phone-native-0.2.3-1000203-unsigned.hap`（`19,259,193 B`，SHA-256: `12030016670070e7b11084da90d28a6aacd65594588697bcf123978878777232`）
  - `svbox-Android-pc-tablet-0.2.3-1000203-unsigned.hap`（`19,260,898 B`，SHA-256: `4e0b9ad13650229b0f39cad1467cfc542a9bdd63e5b09087e49f3f9d63079a57f`）
  - `svbox-Android-pc-tablet-0.2.3-1000203-release-signed.app`（`19,277,782 B`，SHA-256: `c2530d325981a57c4e18a720bbe6ca9b199dc5f5b0dffcd86e741d63164c76ec`）

---

## [0.2.2] (`1000202`) — 2026-12-26（修复 `0.2.1` 开机死锁 + 硬件摄像头/麦克风直通 + 低时延音频与播放器音画同步）

### 1. 紧急修复 `0.2.1` 开机无法进入系统（Phase 550 vs Phase 1000 循环死锁）与挂载上限
- **根因定位**（基于用户导出的 `svbox-diag-inst_0-1798267226575.txt`）：
  - `SvboxWmAgent.isSystemFullyBooted()` 原先存在错误兜底（`queryIntentActivities >= 2 && !atm.getAllRootTaskInfos().isEmpty()`），在 `StartWindowManager` 阶段、`ActivityManagerService.systemReady()` 设置 `mProcessesReady = true` **之前**即提前返回 `true`。
  - 导致 `Index.ets` 下发 `SET_SAF_BRIDGE 1` 与 `android_runtime.cpp` 触发 `runPostBootSettings()` 在 `mProcessesReady == false` 时抢跑 `cmd role add-role-holder` / `pm enable|disable`，将 `com.android.permissioncontroller`（UID `10080`）与 `android.ext.services`（UID `10072`）放入 `mProcessesOnHold`（`pid == 0`）。
  - 系统推进至 `Phase 550`（`PermissionPolicyService.grantOrUpgradeDefaultRuntimePermissionsIfNeeded`）绑定权限服务时，`ActiveServices.bringUpServiceInnerLocked` 命中在队列中的 `ProcessRecord` 而跳过 `startProcessLocked()`，而 `mProcessesOnHold` 仅在 `Phase 1000` `finishBooting()` 才清空，形成永久循环死锁并在 65s 被 Watchdog `SIGKILL`。
- **三处修复与验证**：
  - `wm_agent/SvboxWmAgent.java`：`isSystemFullyBooted()` 严格要求 `"1".equals(SystemProperties.get("sys.boot_completed", "0"))`（移除提前兜底）；`initServices()` 等待上限由 `200×250ms`（50s）提升至 `800×250ms`（200s）；`cmdSetSafBridge()` 工作线程额外等待最多 60s 直至 `isSystemFullyBooted()` 为真。
  - `hap/entry/src/main/cpp/android_runtime.cpp`：`runPostBootSettings()` 在执行任何 `settings`/`pm`/`ime`/`cmd role` 命令前循环等待 `getprop sys.boot_completed == 1`（上限 90s）。
  - `svbox/src/payload/include/config.h`：`CONFIG_MAX_BINDS` 由 `64` 扩容至 `128`（`0.2.1` 默认挂载达 `62/64`，追加 1 项自定义挂载即可溢出）；通用 `svbox` 回归：75-bind 冒烟测试 + `check_payload_abi.py` 29/29 + `test_paths.py` 28/28 全通过。
  - 本机实测验证：`logcat` 中 `OnBootPhase_1000` 于 `L10759` 完成，全部 post-boot `cmd`/`pm`/`content call` 严格落于其后（`L11769–L12925`），`sys.boot_completed=1`、`SYSTEM_DOCUMENT_MANAGER=com.android.documentsui`、`SvboxWmAgent online`。

### 2. 低时延音频播放、硬件麦克风直通、硬件摄像头直通与播放器优化
- **低时延音频播放 & 播放器音画同步**：
  - 宿主侧 `ohos_bridge/{include,src}/audio_bridge.{h,cpp}`：启用 `OH_AudioRenderer` `AUDIOSTREAM_LATENCY_MODE_FAST`（自动回落 `NORMAL`），动态环形缓冲（FAST 模式下高水位 ~42ms / 目标 ~18ms / 5ms 回调），唤醒 `OH_AudioRenderer_Flush` 清陈旧缓冲，`SO_RCVBUF=16384`，空闲暂停延迟 2.5s；`ServerLoop` 升级为多线程全双工架构（`SVAU` 播放流与 `SVMC` 录音流互不阻塞）。
  - 客体侧 `audio_hal/audio_primary_svbox.c`（同步重编 64 位 & 32 位 HAL，打包 `libsvbox_audio_primary.so`）：输出 HAL 缓冲降至 `10 ms`（480 帧 @ 48kHz）、上报延迟 22ms，实现并二进制校验偏移的 `out_get_presentation_position()`（`slot[24]`）与 `in_get_capture_position()`（`slot[17]`）。
  - 硬件视频解码队列回压 `ohos_bridge/src/avcodec_bridge.cpp`：输出队列增加满载回压等待（`cvSpace`），避免暂停/Seek 时覆盖未读共享内存槽位。
- **硬件麦克风直通（`OH_AudioCapturer` → Android `AudioIn`）**：
  - `audio_bridge.cpp` 动态加载 `OH_AudioCapturer`（兼容 API 20+ 与 API 10+ 回调），优先 `FAST` 低时延采集并自动回落 48kHz + 实时线性重采样/声道混音，断连即释放麦克风，未授权平滑回落静音节拍。
  - `audio_primary_svbox.c` 实现实时 `in_read()`/`in_standby()`/动态缓冲/静音控制；`android_runtime.cpp` 注入 `/vendor/etc/primary_audio_policy_configuration.xml`（48kHz 优先输出 + 8k–48k 单/双声道录音）并声明 `android.hardware.microphone`。
- **硬件摄像头直通（`OH_Camera` → Android 14 AIDL V2 `ICameraProvider`）**：
  - 宿主侧 `ohos_bridge/{include/ohos_bridge/camera_{bridge,proto}.h,src/camera_bridge.cpp}`：经 `/ipc/camera.sock` + `SCM_RIGHTS` 共享 memfd（3 路 NV21 轮转槽 + 1 路 JPEG 拍照槽），动态加载 `OH_Camera` + `OH_ImageReceiverNative`，通过 `OH_NativeBuffer_MapPlanes` 去 stride 打包 NV21，内置基线 NV21→JPEG 编码器，关闭即释放，无权限/无硬件回落动态彩条。
  - 客体侧新增独立预签名 Android 14 AIDL V2 相机 HAL `camera_hal/svbox_camera_service.cpp`（打包为 `libsvbox_camera_service.so`），完整实现 `ICameraProvider/internal/0`、`ICameraDevice`、`ICameraDeviceSession`、gralloc 缓存、异步采集线程、单调时间戳与 EXIF/3A 元数据；注入 `/vendor/etc/vintf/manifest/svbox-camera.xml` 与干净的 `/vendor/etc/svbox_media_profiles.xml`（修复上游 `quality="720p "` 尾随空格导致 Camera1 预览列表为空与 Zygote 崩溃）。
- **权限与设置页 UI**：
  - `hap/entry/src/main/module.json5` 及三语资源声明普通用户授权权限 `ohos.permission.CAMERA`、`ohos.permission.MICROPHONE`（全设备无需 ACL）；`UserDirHelper.ets` / `EntryAbility.ets` / `DeviceSettingsDialog.ets` 增加顺序授权、系统设置页二次引导及「声音与外设」页实时授权状态与一键授权入口。
- **本机 HarmonyOS PC（`HAD-W32`）外设真机实测**：
  - 低时延音频：`48000 Hz 2 ch fast=1 cbFrames=240 ringCap=8064B target=3456B`，`AudioOut_D HAL frame count=480`，`correctedJitterMs(ave=0.0007ms, std=0.28ms)`，`AAudioStream_getTimestamp rc=0`。
  - 麦克风全双工：`48000Hz 1ch fast=1`，AAudio 同步播放+录音 690ms 稳定收发 `28800` 帧（`peakIn=32767, avgAbs=4237`，`in_get_capture_position rc=0`，关闭即释放）。
  - 摄像头预览与拍照：`OH_Camera first hardware frame received: 1280x960`，Camera1（`mMap.size=55`）与 Camera2 预览稳定输出 110 帧且零时间戳警告，实拍 JPEG+EXIF（`166,537 B`）校验通过，退出即释放。

### 3. `0.2.2` 发布包产物与审计
- 清理历史未使用的 0-WCM 遗留库（`libsvbox_loader.so` / `libsvbox_payload.so`），打包新增预签名 `libsvbox_audio_primary.so` 与 `libsvbox_camera_service.so`，安装包精简至约 **19.3 MB**（0 HSP）。
- `scripts/build-unified-release-app.py` 审计与验签全部 PASS（`svbox` 纯净度 0 违规，`entry-default` / `entry-phone` / `.app` 全通）：
  - `svbox-Android-phone-native-0.2.2-1000202-unsigned.hap`（`19,256,417 B`，SHA-256: `ecb1362cd349f35ebb455172efad513c246ff6304dc075713341756268535ad4`）
  - `svbox-Android-pc-tablet-0.2.2-1000202-unsigned.hap`（`19,258,050 B`，SHA-256: `77623151cca01a522ef74d71c01c55143858f652b2da589078ac433718ffa22e`）
  - `svbox-Android-pc-tablet-0.2.2-1000202-release-signed.app`（`19,274,932 B`，SHA-256: `d8716f51e442671586108304d4eb1c7a48a1ce100f4e927575bd3f81fe4a9a1a`）

---

## [0.2.1] (`1000201`) — 2026-12-25（手机端 6 大核心缺陷清零 + `svboxL` GPU/输入/剪贴板/窗口体验全量反哺）

### 1. 手机端 6 大核心缺陷根因清零（结合 HarmonyOS 官方文档与设备能力表核验）
- **手机端共享存储与系统文件管理直达**（`UserDirHelper.ets`、`SharedStorageDialog.ets`、`GlobalSettingsDialog.ets`、`DeviceSettingsDialog.ets`、`EmulatorWindowPage.ets`）：
  - 核验 SDK `device-define`：`FolderObtain`（`READ_WRITE_DOWNLOAD/DOCUMENTS/DESKTOP_DIRECTORY`）仅支持 PC/2in1 与平板，手机端调用返回 801。
  - 实现 `DocumentPickerMode.DOWNLOAD` 免目录受限权限持久授权（`Download/<bundleName>/share`，带原沙箱文件自动迁移）、应用内 `SharedStorageSheet` 管理器（接入设备菜单/设置/手机悬浮球）以及 `filemanager://openDirectory` 一键跳转系统文件管理。
  - `saveMediaToHostGallery()` 增加 `PhotoAccessHelper.showAssetsCreationDialog()` 免权限兜底。
- **Android 14 `MediaProvider` + `ExternalStorageProvider` + `DocumentsUI` 全链路修复**：
  - **`svbox` 底层通用修复（0 平台硬编码，57 项 VFS/挂载/owner 回归全通）**：
    - `svbox/src/payload/logic/vfs_walk.c:450`：`vfs_preferred_guest_path()` 同长度宿主前缀由取最早挂载改为取最新叠加挂载（`<=` → `<`），对齐标准 Linux mount-stack 语义。
    - `svbox/src/payload/logic/vfs_ops.c:548`：`owners_apply_mode()` 在 `fchmod`/`fchmodat` 成功后重读实际 inode 权限，若被宿主文件系统（如 HMFS `02771`/`0660`）静默裁剪则自动落盘 `owner.db`。
  - **容器挂载树完整对齐**（`android_runtime.cpp`）：向 `/mnt/{installer,androidwritable,pass_through,user}/0/emulated/0` 全部补齐 `/0`、`HarmonyShare` 与 `extra_mounts` 子挂载并将静态 `/storage/emulated/0` 置末，解决 `MediaProvider`（`MOUNT_EXTERNAL_PASS_THROUGH`）规范化出 `/mnt/user/0/emulated/0` 被错判为 `internal` 卷的问题；实机 `external_primary` 163 ms 扫描写入 52 条记录。
  - **`SYSTEM_DOCUMENT_MANAGER` 角色冲突修复**（`ime_bridge/build.py`、`wm_agent/SvboxWmAgent.java`、`android_runtime.cpp`）：移除 `SafBridgeActivity` 的 `ACTION_OPEN_DOCUMENT`（保留 `GET_CONTENT`/`CREATE_DOCUMENT`/`PICK_IMAGES`），消除 `DocumentManagerRoleBehavior` 冲突，`com.android.documentsui` 稳定持有 `android.app.role.SYSTEM_DOCUMENT_MANAGER`。
  - **`svbox_netd.c` 慢启动加固**：`add_service_retry()`（60×100 ms）消除 `vold`/`netd` 注册竞态，补齐标准媒体目录并递归 `chmod 0777`。
- **内置轻量化浏览器 `SvboxBrowser.apk`**（`browser/`、`scripts/stage_bundle_assets.py`、`android_runtime.cpp`）：
  - 替换无 `DownloadListener` 的 AOSP `Browser2`，支持 `DownloadManager` + `HttpURLConnection` 兜底 + `data:`/`blob:` JS 桥接 + RFC 5987 文件名解码 + `MediaScannerConnection` + 文件上传；实机冷启拉取 HTTP 附件成功落盘 `/storage/emulated/0/Download/`。
- **固件下载防重复提示与手机无 `symlink(2)` 适配**（`module.json5`、`BackgroundKeepAlive.ets`、`ImageManager.ets`、`FirmwareManagerDialog.ets`、`napi_init.cpp`、`android_runtime.cpp`）：
  - `EntryAbility` 声明 `dataTransfer` 后台模式保护下载；严格校验字节大小、`1f 8b` gzip 魔数与 `gzerror()`，禁止残包静默写 `.ready`；统一 `entryExists()`（`lstat`）检测 `linker64`，并在宿主拒绝 `symlink(2)` 时自动从 `com.android.runtime` APEX 物化 `linker64`/`linker`；下载完成自动对齐设备 `baseImageId`。
- **导入文件防遮盖与即时入库**（`Index.ets`、`EmulatorWindowPage.ets`、`ShareAndSafBridge.ets`、`android_runtime.cpp`）：
  - 全部导入入口统一写入 `resolveBestShareDir()`，导入后调用 `chmodWorldRw()` 与 Android 14 `content call --uri content://media --method scan_file`；启动时自动通过 `MergeDirMove()` 迁移历史被遮盖文件。

### 2. `svboxL` 体验与 GPU / Vulkan 1.2 优化全量反哺
- **GPU `svbox_shm` 双架构合包 + Maleoon 916 SPIR-V 净化 + Vulkan 1.2 对齐**（`gpu/android_guest/svbox_spv_ssa.hpp`、`gpu/android_guest/CMakeLists.txt`、`goldfish_vulkan.cpp`、`goldfish_vk_counting_guest.cpp`、`goldfish_vk_reserved_marshaling_guest.cpp`、`hap/entry/libs/arm64-v8a/libgfxstream_host.so`）：
  - 完整重编 ARM64 + ARM32 Guest GPU 库并同步含 `svbox_shm_copy_from/to` 的宿主 `libgfxstream_host.so`；
  - 在 Android Vulkan HAL 接入 `SanitizeSpvForMaleoon()`（`O(N)` 零分配快路径）、修复 `VkFramebufferCreateInfo` imageless 线格式（与 `svboxL` `--wrap` 零冲突）、包装 `vkCreateRenderPass2/KHR` 64-bit 句柄、将 6 项 Vulkan 1.2 KHR/EXT 别名路由至 Host 核心 opcode。
- **键鼠与触控板体验反哺**（`ohos_bridge/include/ohos_bridge/input_bridge.h`、`ohos_bridge/src/input_bridge.cpp`）：
  - `InjectLinuxKey()` 释放 `Ctrl`/`Alt`/`Meta` 前原子释放组合键（消除鸿蒙吞 `KEY_UP` 导致的无限连发）；过滤鼠标滚轮 `END`/`CANCEL` 重复包；新增 120Hz `TrackpadCoastLoop` 鸿蒙原生指数阻尼惯性滚动。
- **事件驱动剪贴板与窗口渲染纪律**（`InputBridgeHelper.ets`、`EntryAbility.ets`、`EmulatorWindowAbility.ets`、`AppWindowAbility.ets`、`EmulatorWindowPage.ets`、`AppWindowPage.ets`、`Index.ets`、`MultiOpenWallView.ets`、`android_runtime.{h,cpp}`）：
  - 接入 `pasteboard.on('update')` + `getChangeCount()` 零权限预检；全部画布加 `.renderFit(RenderFit.RESIZE_FILL)`；窗口退后台/进 Dock `>= 1.5s` 唤醒时启用 120ms `APP_NAP` 解冻缓冲窗。

### 3. `0.2.1` 发布包产物与实机验证
- 通过 `scripts/build-unified-release-app.py` 产出并验签 `release-out/v0.2.1/` 全部 5 份包体（0 HSP，~21 MB，`svbox` diff 纯净度检查 PASS）：
  - PC/平板 AppGallery 正式签名 `.app` / `.hap`、GitCode PC/平板未签名 `.hap`、GitCode 手机未签名 `.hap`、手机调试签名 `.hap`。
- 本机 HarmonyOS PC（`HAD-W32`）实测：`HWC missed frame count: 0`，`MediaProvider`、`ExternalStorageProvider`、`SYSTEM_DOCUMENT_MANAGER`、`HarmonyShare`（`0777`）、`SvboxBrowser` 实机下载、`Gallery2` 与 `DocumentsUI` 全量通过，0 `FATAL EXCEPTION`、0 `SIGSEGV`、0 `VK_ERROR`。

---

## [0.2.0-rc2] — 2026-12-14（MT-SB Wave 5/6、Stage 3 Region-JIT 基础设施、分发策略调整与原生 Vulkan 顿挫定位）

### 1. 手机模式收尾：MT-SB Wave 5/6 + Stage 3 Region-JIT（`L3v2`）
- **MT-SB Wave 5 / Wave 6 引擎优化**（`musttail_engine.cpp`、`ota_rules.cpp`）：
  - 落地块链直连、IC 缓存、Top-6 Unity 3D NEON/FP 指令族、16 项 Return Address Stack（RAS）、标量宏指令融合（`ADRP+ADD/LDR`、`MOVZ+MOVK`、`CMP+B.cond`），`max_chain_blocks` 提升至 `8192`。
  - 《Petit Planet》720p 3D 实时世界稳态帧率由基线 **`4.00 FPS` 提升至 `10.89 FPS`**（`2.72×`，中位帧 `83.3 ms [12 FPS]`，最快帧 `66.7 ms [15 FPS]`，0 崩溃、0 花屏），`PROF_FB` 慢路径回退率压低 **4.44×**（`0.600% → 0.135%`）。
  - `SVBoxBench` 连续 2 轮 **9/9 bit-exact 校验通过**（`so_neon_codec=0.814 ms`、`so_fp_matrix=10.942 ms`、`so_mt_4t=28.531 ms [3.36×]`、`jni_200k=5.751 ms [34.78M/s]`、`arena_memcpy=35.16 GB/s`）。
- **Stage 3（`L3v2` Multi-Memory Region-JIT）基础设施与实测结论**（`hybrid_rpc_proto.h`、`wasm_aot_compiler.{h,cpp}`、`hybrid_jit_server.cpp`、`bridge_entry.cpp`）：
  - 升级 SPSC Aux 至 32 KiB + 12 KiB `mem1` 栈窗口直连读/写、8 字节粒度 diff 回写（`flushMem1WinBeforeCommit`，解决多线程并发栈帧覆盖问题）、修复向后 `BL`/`B`/`$bail` 有符号偏移截断（`i64.extend_i32_s`）。
  - **架构边界结论**：单循环重计算内核在 V8 TurboFan 中可达原生速度（`11.5 ms, slowMem=0`），但因鸿蒙 FORT 跨进程 SPSC 固定往返耗时 `15–40 µs`，而 Unity/IL2CPP 95%+ 热函数每隔 `1–15 µs` 即跨函数 `BL` 侧退出，开启动态单函数 L3v2 提升反而略降帧率（`9.98 vs 10.89 FPS`）。因此默认关闭动态单函数 L3v2（`kEnableDynamicMtsbL3v2 = false`），保留全部基础设施与「Wave 6 MT-SB + 离线 `.wcache` AOT」最优组合。

### 2. 原生 WCM 模式高画质 30 帧偶发顿挫根因定位（PC 端后续优化项）
- 已定位原生 WCM 模式（可稳满 30 帧高画质，但转视角/进新场景出现类着色器编译顿挫）的三处根因：
  1. **主因**：`gfxstream` `VulkanQueueSubmitWithCommands` 进程全局 `seqno`（`VkEncoder.cpp:5415` / `VkDecoder.cpp:173,4638`）导致后台线程 `OP_vkCreateGraphicsPipelines` 编译 Maleoon 916 管线（20–150 ms）期间，主渲染线程 `vkQueueSubmit` 死等 `wait:vkSeqno`，把异步着色器编译强行串行卡死主画面。
  2. **次因**：`ResourceTracker.cpp` 未暴露 `VK_EXT_pipeline_creation_cache_control` / `VK_EXT_graphics_pipeline_library`，无法跳过缓存未命中管线的同步等待。
  3. **辅因**：无 `GlDirectMem` 下 `AF_UNIX` 影子显存逐 4 KiB 页 `memcmp` 扫描 + Socket 传输（`apply_guest_patches.py:230-334`）在高画质大贴图 Staging 上传帧叠加瞬时峰值。

### 3. 分发策略调整
- 暂停手机端 0-WCM FORT 模式继续深度压榨，后续改为：**PC 端主攻应用市场上架（聚焦原生 WCM 体验与上述 Vulkan 管线防卡顿优化），手机端通过 GitCode 渠道独立分发**。

---

## [0.2.0] (`1000200`) — 2026-12-11（多端合一发版就绪：PC/平板原生 + 手机 0-WCM FORT 加速 + 硬件视频解码直通）

### 1. 手机模式 0-WCM + FORT 混合加速与性能攻坚（Wave 1 – Wave 6D）
- **FORT Wasm AOT + MT-SB 双引擎（`PICv14`）**：
  - 实现 `arm64_jit_core`（PIC Wasm AOT 编译器 + `.wcache` 持久化缓存 + 4 核 Worker Isolate 共享 4 GiB 零拷贝 memfd 窗 + 热点优先 Chunk 0）与进程内 `MT-SB` 超级块解释器。
  - 修复 `libil2cpp.so` 64 MiB 快照限制与脱壳快照（Timing B）内存 ELF `.eh_frame` 精确函数表解析，支持《炉石传说》等大型 Unity 3D 游戏与哔哩哔哩闭源库。
  - 实现 **4 GiB 零拷贝 Arena**（修复 `hybrid_exec.c` 非零 `hint` 匿名 `mmap` 拒载问题，并在 `hybrid_linker` 为未签名 `.so` 接管 `malloc/calloc/realloc/free` 落窗）。
  - 实现 **离线预签名 SVC 跳板**、**Android ART 原生 AOT 提速（`speed` 编译）** 与 **JNI 快路径优化**。
- **跨平台基准测试套件（`SVBoxBench`）**：
  - 新增 `bench_suite/` 同源跨平台性能测试套件（鸿蒙原生 CLI + Android APK），覆盖 CPU、内存、I/O、未签名 `.so` 算力、4 GiB Arena、ART Java、JNI、SQLite 与 GLES/Vulkan，含 9 项 bit-exact 校验。
  - 手机模式（`org.svbox.android.phonetest`，0-WCM + FORT + 离线 SVC）实测相对鸿蒙原生 / 卓易通比例（`9/9` bit-exact，0 崩溃）：
    - `CPU SHA-256`：`1811.02 MB/s`（鸿蒙原生 `100.7%`）｜`内存带宽`：`21.30 GB/s`（`117.0%`）｜`顺序写`：`822.61 MB/s`（`99.9%`）｜`顺序读`：`3630.95 MB/s`（`96.2%`）
    - `整数密集 (4M)`：`23.96 ms`（`99.6%`）｜`4 核并行 (4T)`：`29.72 ms`（`105.1%`）｜`Arena malloc/free`：`12.48 ms`（`88.8%`）｜`Arena mmap(hint)`：`9.48 ms`（`97.8%`）｜`Arena memcpy`：`33.40 GB/s`（`80.5%`）
    - `SQLite 200 事务`：`302.60 tx/s`（卓易通 `127.7%`）｜`GLES 填充率`：`7502.70 MPix/s`（`93.7%`）｜`GLES DrawCall`：`179.95 k/s`（`98.0%`）｜`ART Java (20M)`：`75.63–79.77 ms`（`79.4–83.8%`）｜`JNI 桥接 (200K)`：`5.84–6.85 ms`（`69.2–81.2%`）

### 2. Android 14 `MediaCodec (Codec2 HAL)` → 鸿蒙 `AVCodec Kit` 硬件视频解码直通 + GPU YUV 着色器
- **宿主 `AvcodecBridge`（`ohos_bridge/src/avcodec_bridge.cpp`）**：
  - 对接鸿蒙原生 `OH_VideoDecoder`（`OMX.hisi.video.decoder.avc` / `OMX.hisi.video.decoder.hevc`），通过 `/ipc/avcodec.sock` + `SCM_RIGHTS` 8 槽位共享 `memfd` 帧环传输解码帧，并实时输出 `/ipc/avcodec_status.json`。
- **预签名 Android 14 Codec2 HIDL 服务（`codec2_hal/svbox_codec2_service.cpp`）**：
  - `-nostdlib` 独立编译，向 `hwservicemanager` 注册 `android.hardware.media.c2@1.2::IComponentStore/default`，以 `hw-accelerated=1, vendor=1, software-only=0, rank=1` 暴露 `c2.svbox.avc.decoder` 与 `c2.svbox.hevc.decoder`。
  - 修复 `SimpleC2Component` `enable_shared_from_this::__weak_this_` 初始化与 `std::__1::function` SBO `DefaultIntfDeleterClosure` ABI；`fetchGraphicBlock` 使用纯 `C2MemoryUsage::CPU_WRITE (4ULL)`。
- **GPU 硬件 YUV 着色器与零回读（`gralloc_old.cpp` + `renderControl_enc.cpp`）**：
  - 根因定位：此前无 Goldfish DMA 时，`gralloc_old.cpp` 在 `lock` 阶段做 6.2 MB `rcReadColorBuffer()` 回读，在 `unlock` 阶段跑标量 `yuv420p_to_rgb888()` 并传 6.2 MB RGB888，导致哔哩哔哩播放页仅 `10.0 fps`（顶栏 `4/60Hz`，最大抖动 `249 ms`）。
  - 修复：为 `YCbCr_420_888` / `YV12` 创建 `GL_RGBA8` + `FRAMEWORK_FORMAT_YUV_420_888` ColorBuffer，通过 `rcUpdateColorBufferWithSize_enc` 直传原始 YUV（带宽减半）交由宿主 Maleoon GPU `YUVConverter` 着色器转色，并针对写独占 Codec2 `C2GraphicBlock::map()` 跳过 `rcReadColorBufferYUV` 回读。
- **实测结果**：
  - 1080p60 高码率（64.8 Mbps）Surface 模式：`c2.svbox.avc.decoder` `532.28 ms`（`169.1 fps`）vs `c2.android.avc.decoder` `1202.99 ms`（`74.8 fps`），硬解吞吐达软解的 `226.1%`。
  - 哔哩哔哩真机播放页 `SurfaceView`：从 `10.0 fps`（`median 95–120 ms, max 249 ms`）提升至 **`28.4–29.5 fps`**（`median 33.4–33.5 ms, p90 36.0–49.4 ms, max 72.1 ms`），VPU+IPC 单帧仅 `0.57–0.60 ms`，`0` 错配日志、`0` 崩溃。

### 3. 手机模式窗口限制与全量中英文文案梳理
- **手机模式限制仅支持「传统模拟器（独立窗口）」**：
  - 在 `DeviceProfile.ets` 新增 `isPhoneStandaloneOnlyMode()` / `supportsFreeformAppWindow()` / `supportsMultiOpenWall()` 统一门控（覆盖 `phoneTargetBuild` 与手机/折叠屏形态）。
  - `InstanceModel.ets` 强制手机模式所有实例使用 `runMode='emulator'`、`displayHost='standalone'`、`fusionDeviceId=''`。
  - `Index.ets` / `AppsPage.ets` / `EmulatorWindowPage.ets` / `AppWindowAbility.ets`：隐藏「拆出独立窗口」「多开墙」「自由窗口」及桌面快捷方式入口；在应用中心点击应用自动在传统模拟器独立窗口中打开并执行 `LAUNCH_APP 0`；`AppWindowAbility` 增设兜底重定向。
  - `GlobalSettingsDialog.ets` / `DeviceSettingsDialog.ets` / `CreateInstanceDialog.ets`：手机模式下清晰说明当前仅支持传统模拟器独立窗口，自由窗口 / 应用融合模式将在后续版本开放。
- **UI 文案与 i18n 整理**：
  - 补全 `AppsPage.ets` 与 `BenchmarkDialog.ets` 剩余中英文 `tr()` 本地化；清理用户界面中的底层研发术语（`1.0×` / `零 JIT` / `WCM/W^X` / `phone-probe` / `gfxstream` / 过期拦截提示），统一展示「传统模拟器（独立窗口）」「应用融合（自由窗口）」「FORT 混合加速」。

### 4. Stage 1 存量缺陷修复与多端基础设施（已合入 `0.2.0`）
- **[#1 GMS 下载管理与统一入口]** `AndroidRuntime::SetSandboxFiles()` + `FirmwareManagerDialog` 纳入 `gms_full` / `gms_microg`。
- **[#2 自带 Files 及 SAF 导入导出白屏]** `svbox` `pb_proc_peer_call()` 解决 HongMeng `hidepid` 兄弟进程 `/proc/<pid>` 误判，Files 冷启 `770–818 ms` 秒开。
- **[#3 GMS / GSF ID 异常]** 同步根治 GSF Provider 超时与 GMS ANR，`GmsRegisterDialog` 新增 3 项状态胶囊与一键刷新。
- **[#4 切档/冷重启稳定性]** 修复 `gralloc_old.cpp` `rcEncoder()` 竞态、`gralloc_device_close` UAF 与 `QemuPipeStream` 缓冲。
- **[#5 原生鼠标滚轮 & 触摸板]** NDK `ARKUI_UIINPUTEVENT_TYPE_AXIS` → `InputBridge` → `SvboxWmAgent` `INJECT_SCROLL` 端到端打通。
- **[#6 兼容 HarmonyOS 6.1（API 23）]** 双 product 下调至 `compatibleSdkVersion: "6.1.0(23)"`。
- **[#7 应用中心未就绪误点拦截]** `appsBootCompleted` 门控与自动重拉。
- **[多端合一 `.app` 构建]** `scripts/build-unified-release-app.py` 统一产出 `entry-default.hap`（PC/平板）+ `entry-phone.hap` + `android14_core-phone.hsp`（手机端）。

---

## [0.1.2] (`1000002`) — 2026-12-03（历史基线）
- 实现全端 `HNP=0` 静态 ELF 加载方案（`rawfile/svbox_guest.tar.gz` + `UserspaceExecStaticElf`）。
- 支持 Android 14（64 位及 32/64 位）Vulkan/GLES 渲染、120Hz 刷新率、音频/输入法/文件共享/多开与桌面多窗口模式。
- 完成手机端三档架构硬件探测（Mate X8 / MatePad Air Z / MateBook Pro）及 `phone-vm` Wasm JIT 底座验证。
