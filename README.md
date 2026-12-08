# OES-NPU

OES（Amlogic A311D）硬件加速 fpk —— 适配 fnOS 内核 **6.18.18.c1278-trim**（同时保留 c1191 / c1151）。

包内携带 c1151 / c1191 / c1278 三套内核模块集，安装器按 `uname -r` 里的 cNNNN 自动选套；不适用的成员由 `kos/<内核>/DROP` 声明并按清单剔除，老系统行为不变。重打包保持原包成员权限（644/755 + root:root）。

## 下载

| 版本 | 适配内核 | 文件 | 大小 | SHA256 |
|---|---|---|---|---|
| **v6.2.16.1 (tx)** | **c1278** | [trim.hwaccel-a311d.v6.2.16-c1278-tx.fpk](https://github.com/chuYL666/OES-NPU/releases/download/v6.2.16-c1278-tx/trim.hwaccel-a311d.v6.2.16-c1278-tx.fpk) | 662,507,534 B | `88fec369d900e6e848a64a56423365ec910a1370ab7c17f672d8f6caaf0179d3` |
| v6.2.16 | **c1278** | [trim.hwaccel-a311d.v6.2.16-c1278.fpk](https://github.com/chuYL666/OES-NPU/releases/download/v6.2.16-c1278/trim.hwaccel-a311d.v6.2.16-c1278.fpk) | 646,089,947 B | `b9238cda14bf59f294cc664fb0747a289b507bfcdff674e99db4656fad71fa85` |
| v5.9.36 | c1191 | [trim.hwaccel-a311d.v5.9.36.fpk](https://github.com/chuYL666/OES-NPU/releases/download/v5.9.36-c1191/trim.hwaccel-a311d.v5.9.36.fpk) | 657,568,329 B | `04a1fd988c58abd4d17856b08a8787f5b9e84d78d13d54075d5c8c42c587de8c` |
| v5.9.20 | c1191 | [trim.hwaccel-a311d.v5.9.20-c1191.fpk](https://github.com/chuYL666/OES-NPU/releases/download/v5.9.20-c1191/trim.hwaccel-a311d.v5.9.20-c1191.fpk) | 640,727,763 B | `9457a18f4a4baf2fa5263f2cdcdf9fc4a4e1b4e2b16d6a916e523ded24533262` |
| v5.9.18 | c1191 | [NPUtrim.hwaccel-a311d.v5.9.18-c1191.fpk](https://github.com/chuYL666/OES-NPU/releases/download/v5.9.18-c1191/NPUtrim.hwaccel-a311d.v5.9.18-c1191.fpk) | 624,502,593 B | `f9609975c4eb5f0b3cac8f6d870d3ba9703975354e135335540ea3f30c83f20e` |

v5.9.20 比 v5.9.18 多 3 个 HEVC 上电模块（`oes_fclk_on` / `oes_wave_on2` / `oes_vcopy2`），共 16 个 `.ko`。

## v6.2.16.1 tx（相册转码提速，c1278）

在 v6.2.16 之上把 v5.9.36 的两个垫片并进包，装完即生效，不必再手工改 drop-in：

| 垫片 | 作用 |
|---|---|
| `oes_scalefix.so` | SDR 链上的 `scale_opencl` 整段改写成 `scale=...:flags=fast_bilinear`。本机 GPU 落到 llvmpipe、panfrost 作业永不执行，走 OpenCL 缩放纯属浪费：4K 竖屏 333 帧 **57.4 s → 12.1 s**，PSNR = inf |
| `oes_encfix.so` | `hevc_v4l2m2m` 等硬编器请求改判 `libx264` + `preset=ultrafast` |

`LD_PRELOAD` 变成 `oes_scalefix.so:oes_encfix.so:` + 原有五个；`install_callback` 把这两个 `.so` 一并原子落位（不参与主链 `_HAVE_LIB` 判定，缺了只记日志）。其余能力与 v6.2.16 完全一致。

**一个需要自己观察的点**：这两个垫片不申请 CMA，但本机实测带它们跑时 `CmaFree` 长期只有 2～20 MB，摘掉后立刻回到 470 MB。相关性很强、因果未证实（也可能只是重启释放了旧缓冲）。装完先看 `/proc/meminfo` 的 `CmaFree`，低于 100 MB 就把这两个 `.so` 从 `LD_PRELOAD` 摘掉，其余硬件加速不受影响。

## v6.2.16 适配内核 6.18.18.c1278-trim（fnOS 1.2.1202）

OTA 把内核从 c1191 换成 c1278 后，旧的 c1191 模块集 vermagic 不符，加载即失败，且失败单元会无限重启刷日志、反复吃 CMA。本版按 c1278 重新落地三块能力：

| 能力 | c1278 实测 | 关键改动 |
|---|---|---|
| VPU 硬解 | `VPU_READY` 7/7 | `oes_codec_io` / `oes_vdec_bridge3` / `oes_venc_m2m` / `oes_clkfix` 用 6.18.18.c1278 头文件原生重编；VC-1 canvas LUT 修复改按 DT compatible 取 platform_device 的 drvdata（新内核 `meson_canvas_get` 改为按 canvas phandle 找 provider，旧写法全部返回 ENODEV） |
| NPU | `NPU_READY`，5 连跑 5.7~5.9 ms，中断每次 +5 | 系统自带 galcore 6.4.11 的 ioctl 被裁剪（`drv_ioctl` 无符号、ksymtab 为空、kprobe 零命中），与任何用户态库都无法通信，只能改回随包 6.4.6；该驱动在新 DT 上必须走 genpd 上电，而 `pm_runtime_get_sync` 只供电不解复位，缺 `reset_control_deassert` 时一访问寄存器就整机重启；补回被 `#ifndef NO_DMA_COHERENT` 静默剔除的 `dma` allocator，并把 64 MB 连续分配挂到默认 CMA 池 + `DMA_ATTR_FORCE_CONTIGUOUS`（6.18 的 dma-direct 只走 alloc_pages，单次连续分配被 MAX_ORDER 卡在 4 MB） |
| HEVC 硬编 | 720p 30 帧 32,049 B；1080p 60 帧 85,544 / 85,997 B，零 encode error | `oes_fclk_on` / `oes_wave_on2` / `oes_vcopy2` 三件按 c1278 重编。真根因既不是 CMA 不足，也不是 canvas 钩子：`oes_vcopy2` 把可写物理范围写死在 `0xa3000000` 起 100 MB，而 c1278 的 codec-mm 是 896 MB **动态 CMA 池**、VPU 缓冲物理地址浮动 ⇒ 合法地址被范围检查拒绝 ⇒ 每帧 `[w4enc] Y 平面写入失败` ⇒ `-EIO`。范围放宽到 `0x40000000 / 0xc0000000` 后立即出流 |
| GPU | 走厂商 `mali_kbase` | panfrost / faux_mali / cavfix / ge2d2 / mpgpu 读数模块在该内核没有可用重编产物，按 `kos/c1278/DROP` 剔除；留着会让 ABI 预检判不符并触发全局降级，把能用的 VPU 一起摘掉 |

H.264 / HEVC **8 bit 编码 PASS**；10 bit FAIL 属这颗 Wave420L 的硬件边界，不是适配问题。

### 与 v5.9.36 的差异

v5.9.36 是 c1191 上的相册转码提速版，用三个 `LD_PRELOAD` 库把链路改判到 CPU（CPU 缩放替代 `scale_opencl`、编码器改判 libx264 ultrafast、H.264 软解），4K 竖屏全链 17.0 s → 6.8 s。

**6.2.16 的 mediasrv drop-in 不带这三项**（`LD_PRELOAD` 只有 `oes_vdec_fix` / `oes_hdr_fix` / `oes_avfix` / `oes_swdec_fallback` / `oes_cachecopy`），相册 SDR 转码会回到 `scale_opencl`（本机落在 llvmpipe）的速度。要两者兼得，需把 v5.9.36 的 `oes_scalefix.so` / `oes_encfix.so` 手工并入 6.2.16 的 drop-in 预载列表。

## v5.9.36 相册转码提速（c1191）

问题出在这颗 SoC 的 GPU：Mali-G52 能 probe、`/dev/dri` 在、OpenCL 能枚举平台，但**提交的作业永不执行**（`gpu sched timeout`、L2/shader/tiler `power transition timeout`、中断计数恒 0）。mediasrv 的 SDR 链路把缩放交给 `scale_opencl`，实际落在 rusticl→llvmpipe（纯 CPU），4K 竖屏只有 5.8 fps。

v5.9.36 用三个 LD_PRELOAD 库把这条链改判到 CPU 快路径：

| 改动 | 库 | 效果 |
|---|---|---|
| SDR 链 `format=nv12,hwupload,scale_opencl,hwdownload` → `format=yuv420p,scale=W:H:flags=fast_bilinear` | `oes_scalefix.so`（新增） | 4K 竖屏 333 帧 57.4s→12.1s；1440×3200 HEVC 10s 窗口 122.8s→20.9s |
| 编码器按名改判 `libx264`，preset `veryfast`→`ultrafast` | `oes_encfix.so`（新增） | 720p 62s：18.3s→11.2s |
| H.264 偏好软解（`h264_v4l2m2m`→`h264`） | `oes_swdec_fallback.so`（v2） | 720p 硬解 127 fps / 软解 505 fps；4K 竖屏 29 fps / 71 fps |

三条叠加：**4K 竖屏全链 17.0s → 6.8s**。画质 `PSNR=inf`（333/333、898/898 帧与纯软件参考逐帧字节一致）。

H.264 只对 H.264 生效：这颗 VPU 的 HEVC 硬解仍然大幅领先软解（10s 窗口 7.9s vs 30.2s），所以 HEVC 保持硬解不动。

同时修了面板 GPU 占用恒 100% 的假象：panfrost 作业永不完成导致 `record_idle` 从不触发，`busy_time` 等于 `total_time`。`oes_mpgpu_real.ko` 现在连续 40 个采样（约 8 秒）识别到该僵死态就按 0% 上报，debugfs 多一行 `full streak`。

### 开关（可单项回退）

配置在 `/etc/systemd/system/mediasrv.service.d/oes-vdec-fix.conf`，改动后 `systemctl daemon-reload && systemctl restart mediasrv`：

| 变量 | 默认 | 作用 |
|---|---|---|
| `OES_SCALEFIX` | `1` | CPU 缩放替代 `scale_opencl` |
| `OES_ENCFIX` | `1` | 编码器改判 libx264 |
| `OES_ENCFIX_PRESET` | `ultrafast` | x264 preset |
| `OES_SWDEC_H264` | `1` | H.264 走软解 |

安装时会自动把历史上手工添加的 mediasrv drop-in 归档为 `*.bak-v5.9.36`，避免与包内配置重复。

## 安装注意

1. **装前先重启一次**（c1278 起尤其重要）：若上次卸载/安装残留 `vpu` 卡在 `Unloading`，应用中心会以 `[PRECHK] 状态操作不支持`（错误码 10500）中止，只能先重启清状态。
2. 应用中心 → 手动安装 → **从 NAS 添加**（走内置文件浏览器，可全自动；「从电脑上传」会弹系统文件框）。脚本末尾会**自动重启**，约 3.5 分钟；前端可能一直显示“安装中”，以日志 `/var/log/apps/trim.hwaccel-a311d.log` 是否出现“安装完成”为准。
3. 若流程被打断（日志停在 GPU 段、没有“安装完成”），用下面命令续装，脚本幂等可重入：
   ```bash
   sudo systemd-run --setenv=OES_AUTO_REBOOT=0 \
     bash /var/apps/trim.hwaccel-a311d/cmd/install_callback
   ```
4. **自动升级/卸载会把 `/boot/dtb` 30 个文件还原成原厂**，CMA 回到 896 MB × 2。装完务必重跑 CMA 补丁（512 MB × 2）再重启；判据看 `/proc/meminfo` 的 `CmaTotal`：约 1 GB 才对，1.75 GB 说明补丁没生效。
5. **换机器安装前先确认 `/lib/firmware/video/video_ucode.bin` 存在**（约 1.6 MB）。缺失会导致 HEVC 硬解 `vdec_if_init -19` 失败，且补文件后**必须重启**才生效（firmware.ko 只在开机 probe 时填清单）。
6. `oes-hwaccel verify` 涉及 `/dev/video*`，普通用户跑会 `Permission denied` 误判，必须 `sudo`。
7. 每次 fnOS OTA 换内核版本号，本包都需要重新适配一次（`.ko` vermagic + 包内 `kos/cNNNN` 目录）。装 6.2.16 时不必自己重编：包内 `kos/c1278` 已是按新内核重编的产物。
8. **不要在这台机器上对 panfrost 做 `unbind`/`rebind`**：内核会卡在等待一个永不完成的 fence 上，整机失联只能断电。

## 已验证环境

- 设备：OES 盒子（A311D，3.75 GB 内存）
- 系统/内核：
  - fnOS 1.2.1202 / `6.18.18.c1278-trim` → v6.2.16：VPU 7/7、NPU `NPU_READY`、H.264 与 HEVC 8 bit 硬编 PASS
  - fnOS 1.2.1010 / `6.18.18.c1191-trim` → v5.9.36：NPU `NPU_READY`、硬编 `oes_venc_m2m` 在线、硬解 `VPU_READY`（HEVC 10 帧 122880 B/帧，hang=0）、相册 SDR 转码 4K 竖屏 6.8s/10s
- 已知遗留：
  - GPU 仅能 probe，**计算与渲染作业不执行**，`scale_opencl`/OpenCL 路线不可用（v5.9.36 用 CPU 路径绕过；v6.2.16.1 tx 已把该绕过并入包，纯 6.2.16 不含）
  - VC-1 硬解不支持
  - 10 bit 编码不支持（硬件边界）
  - fnOS 面板 GPU 栏在部分版本不显示（`HWINFO_GPU_MISSING`，仅显示层问题）
