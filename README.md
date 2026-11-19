# OES-NPU

OES（Amlogic A311D）硬件加速 fpk —— 适配 fnOS 内核 **6.18.18.c1191-trim**。

原包内核模块锁定在内核 `6.18.18.c1151-trim`，直接安装会被 fpk 的 ABI 预检拦截。本仓库提供重新适配后的版本：有源码的模块用 c1191 headers 真实编译，闭源模块做等长 vermagic 重标记，重打包保持原包成员权限（644/755 + root:root）。

## 下载

| 版本 | 文件 | 大小 | SHA256 |
|---|---|---|---|
| v5.9.36 | [trim.hwaccel-a311d.v5.9.36.fpk](https://github.com/chuYL666/OES-NPU/releases/download/v5.9.36-c1191/trim.hwaccel-a311d.v5.9.36.fpk) | 657,568,329 B | `04a1fd988c58abd4d17856b08a8787f5b9e84d78d13d54075d5c8c42c587de8c` |
| v5.9.20 | [trim.hwaccel-a311d.v5.9.20-c1191.fpk](https://github.com/chuYL666/OES-NPU/releases/download/v5.9.20-c1191/trim.hwaccel-a311d.v5.9.20-c1191.fpk) | 640,727,763 B | `9457a18f4a4baf2fa5263f2cdcdf9fc4a4e1b4e2b16d6a916e523ded24533262` |
| v5.9.18 | [NPUtrim.hwaccel-a311d.v5.9.18-c1191.fpk](https://github.com/chuYL666/OES-NPU/releases/download/v5.9.18-c1191/NPUtrim.hwaccel-a311d.v5.9.18-c1191.fpk) | 624,502,593 B | `f9609975c4eb5f0b3cac8f6d870d3ba9703975354e135335540ea3f30c83f20e` |

v5.9.20 比 v5.9.18 多 3 个 HEVC 上电模块（`oes_fclk_on` / `oes_wave_on2` / `oes_vcopy2`），共 16 个 `.ko`。

## v5.9.36 相册转码提速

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

1. 应用中心 → 手动安装 → **从 NAS 添加**（走内置文件浏览器，可全自动；「从电脑上传」会弹系统文件框）。脚本末尾会**自动重启**，约 3.5 分钟；前端可能一直显示“安装中”，以日志 `/var/log/apps/trim.hwaccel-a311d.log` 是否出现“安装完成”为准。
2. 若流程被打断（日志停在 GPU 段、没有“安装完成”），用下面命令续装，脚本幂等可重入：
   ```bash
   sudo systemd-run --setenv=OES_AUTO_REBOOT=0 \
     bash /var/apps/trim.hwaccel-a311d/cmd/install_callback
   ```
3. 包内验收脚本对 VPU 的判据较旧（要求 `lsmod` 到 `oes_codec_io`），而 c1191 内核已自带 `codec_io_probe`，会误报 `VPU_DOWN`；以 `sudo /usr/local/bin/oes-hwaccel verify` 的结果为准。
4. **换机器安装前先确认 `/lib/firmware/video/video_ucode.bin` 存在**（约 1.6 MB）。缺失会导致 HEVC 硬解 `vdec_if_init -19` 失败，且补文件后**必须重启**才生效（firmware.ko 只在开机 probe 时填清单）。
5. `oes-hwaccel verify` 涉及 `/dev/video*`，普通用户跑会 `Permission denied` 误判，必须 `sudo`。
6. 每次 fnOS OTA 换内核版本号，本包都需要重新适配一次（`.ko` vermagic + 包内 `kos/c1191` 目录）。
7. **不要在这台机器上对 panfrost 做 `unbind`/`rebind`**：内核会卡在等待一个永不完成的 fence 上，整机失联只能断电。

## 已验证环境

- 设备：OES 盒子（A311D，3.75 GB 内存），fnOS 1.2.1010
- 内核：6.18.18.c1191-trim
- 结果：NPU `NPU_READY`、硬编 `oes_venc_m2m` 在线、硬解 `VPU_READY`（HEVC 10 帧 122880 B/帧，hang=0）、相册 SDR 转码 4K 竖屏 6.8s/10s
- 已知遗留：
  - GPU 仅能 probe，**计算与渲染作业不执行**，`scale_opencl`/OpenCL 路线不可用（v5.9.36 已用 CPU 路径绕过）
  - VC-1 硬解不支持（`oes_vc1_cavfix` 加载失败）
  - fnOS 面板 GPU 栏不显示（`HWINFO_GPU_MISSING`，仅显示层问题）
