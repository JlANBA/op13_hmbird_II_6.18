# HMBird II (`sched_ext`) for OnePlus 13 (Linux 6.18)

Open-source kernel driver, Linux 6.18 GKI patches, WALT / Oplus scheduler compatibility fixes, and kernel configuration required to bring up and stabilize **HMBird II (`sched_ext`)** on the **OnePlus 13 (`PJZ110` / `SM8750` / `sun`)** running **Linux 6.18** and ColorOS 17.

---

## What Is Included (Open-Source Only)

### 1. Kernel Driver — `vendor_ext/oplus_bsp_sched_ext/`
GPLv2 kernel module (`oplus_bsp_sched_ext.ko`):
- **`Kbuild` / `main.c`**: Module build rules and initialization entry point.
- **`hmbird_kfunc.c` / `hmbird_kfunc.h`**: BPF kfuncs exposed to `sched_ext` programs (`hb_bpf_is_ux`, `hb_bpf_cpuperf_set`, etc.), with remote-CPU frequency update support enabled.
- **`hmbird_op16_compat.c` / `trace_hmbird_op16.h`**: ColorOS 17 / OnePlus 16 compatibility layer providing 16 additional kfuncs, 9 `tp_btf` tracepoints, and the Linux 6.18 `find_user_dsq(sch, dsq_id)` ABI adaptation.
- **`hmbird_II/`**:
  - `hmbird_II.c` / `hmbird_II.h`: Core HMBird II scheduler integration and cluster topology management.
  - `hmbird_II_freqgov.c` / `hmbird_II_freqgov.h` / `hmbird_II_bpf.h`: `hmbird` cpufreq governor (`mul_tl` target-load scaling, frequency policy) with `HMBIRD_CPUFREQ_MAGIC_BIT` (`1U << 16`) isolating HMBird flags from `SCHED_CPUFREQ_IOWAIT == 1`.
  - `hmbird_II_sysctl.c`, `hmbird_II_critical_task_monitor.c`, `hmbird_II_shadow_tick.c`: Sysctl controls, critical task anti-starvation monitor, and shadow tick timer.
- **`hmbird_CameraScene/`**: Camera scene scheduling controls and tracepoints.
- **`hmbird_dfx.c` / `hmbird_minidump.c`**: Diagnostics, DFX counters, and minidump hooks.

### 2. GKI 6.18 Kernel Patches — `patches/hmbird-ii/`
- **`0001-bpf-verifier-rq-rcu-and-iter-widening.patch`**: Allows the Linux 6.18 BPF verifier to walk RCU pointers across `struct rq` anonymous unions (`donor`/`curr`) and widen iterator scalar bounds so all HMBird II BPF programs pass verification.
- **`0002-sched-fair-ignore-scx-in-vendor-newidle-retry.patch`**: Guards vendor `newidle` retry logic in `pick_next_task_fair()` so `ext_sched_class` tasks are never treated as CFS red-black tree entries during SCX teardown.

### 3. WALT & Oplus Out-of-Tree Driver Fixes — `scripts/`
- **`walt_fix.py`**: Prevents `sched-walt` from triggering `WALT_BUG("double dequeue detected")` during `SCX_ENABLING` / `SCX_DISABLING` transitions.
- **`oplus_fix.py`**: Updates `test_task_is_fair()` in `oplus_bsp_sched_assist` and `oplus_locking_strategy` to exclude `ext_sched_class` tasks (prevents `__rb_erase_color` NULL pointer dereference on detach).
- **`build_walt.sh`**: Builds WALT with `-DCONFIG_OPLUS_FEATURE_SCHED_EXT`.

### 4. Kernel Config Fragment — `perf/gki.conf`
Enables `CONFIG_DEBUG_INFO_BTF_MODULES`, `CONFIG_MODULE_ALLOW_BTF_MISMATCH`, and related options needed for `sched_ext` module BTF and kfuncs.

---

## ⚠️ What Is Missing (Required to Complete a Working Setup)

This repository contains **only open-source kernel/driver code**. To actually run HMBird II on a device, you **must supply the following missing pieces yourself**:

1. **Base OnePlus 13 Linux 6.18 Kernel & Vendor Source Tree**
   - This repo is a standalone HMBird II component bundle, not a full kernel tree.
   - Integrate it into [palazik/op13_kernel_6.18](https://github.com/palazik/op13_kernel_6.18) or [JlANBA/op13_kernel_6.18](https://github.com/JlANBA/op13_kernel_6.18), and pass `OP13_KERNEL_ROOT=/path/to/op13_kernel_6.18` when building `vendor_ext/oplus_bsp_sched_ext` so `Kbuild` can locate the WALT, `sched_assist`, and `frame_boost` headers.
   - Link against `Module.symvers` from both `sched-walt` and `oplus_bsp_sched_assist` via `KBUILD_EXTRA_SYMBOLS`.

2. **Proprietary OnePlus Userspace BPF Loader & Scene Configs (Excluded for Copyright)**
   - **`libhmbirdm.so`** (the proprietary ColorOS 17 userspace library containing the compiled HMBird II BPF objects, normally at `/system_ext/lib64/libhmbirdm.so`).
   - **`sys_hummingbird_scene_config.xml`** (the proprietary scene configuration XML, normally at `/system_ext/etc/sys_hummingbird_scene_config.xml` and `/my_product/etc/extension/sys_hummingbird_scene_config.xml`).
   - **You must extract these from your own OnePlus ColorOS 17 device/firmware** (e.g., OnePlus 15/16 ColorOS 17 firmware) and overlay them via a KernelSU / Magisk module if your stock ROM does not ship a 6.18-compatible `libhmbirdm.so`.

3. **Userspace Trigger & Runtime Governor Tuning (Optional / Recommended)**
   - On ColorOS 17, Game Assistant (`IOplusHmbirdService/default`) may not automatically dispatch HMBird II for all games on a ported kernel.
   - You will need your own userspace trigger / KSU `service.sh` (or native daemon) to:
     - Monitor `/proc/game_opt/game_pid` (or camera / WeChat scenes),
     - Invoke `service call IOplusHmbirdService/default 2 i32 1 s16 "<scene_xml>"` to attach, `i32 9` for heartbeat, and `i32 2` (with debounce) to detach,
     - Tune `/sys/devices/system/cpu/cpufreq/policy0/hmbird/mul_tl` and `policy6/hmbird/mul_tl` after attach (and ensure `resv="0x0"` / `freq_policy="0,0"` in your game XML so prime/big cores are not excluded or stuck at low frequencies).

4. **SELinux Policy Rules (`sepolicy.rule`)**
   - If you deploy `libhmbirdm.so` or a custom trigger via KernelSU, ensure your module includes the necessary `sepolicy.rule` permissions for `hmbird` / `bpf` / `sched_ext` access.

---

## License & Credits

- Kernel driver and patches are released under **GPL-2.0-only**.
- Author: **Shaosu**
- Special thanks to **palazik**, **walunt236**, and **nakixii**.
