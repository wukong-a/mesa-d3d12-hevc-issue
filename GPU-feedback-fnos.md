# GPU 工作回馈上游整理（2026-11-26）

> 整理：唐僧。背景：飞牛 VM（Hyper-V GPU-PV，GTX 1050 分区）认不出 GPU，唐僧带队攻关一夜打通。以下分“能回馈上游的”和“飞牛专属”两类。

## 一、能回馈上游的：Mesa D3D12 VA-API 的 HEVC 问题

**上游：Mesa（gitlab.freedesktop.org/mesa/mesa），D3D12 VA-API 后端。**

### 现象（已实测两次，2026-11-26 22:30、03:33）
- 环境：Hyper-V GPU-PV 虚拟机，Microsoft Basic Render Driver（PCI 1414:008e），Mesa 26.1.6，D3D12 VA-API，/dev/dri/card1（render）。
- H.264 VA-API（h264_vaapi，-bf 0）：通。4K 星际穿越 10 秒转码约 1.1x–1.23x 实时。
- H.265/HEVC VA-API（hevc_vaapi，帧间，有 B 帧）：失败。`Error submitting video frame to the encoder`，`Error encoding a frame: Input/output error`，error code -5，0 帧输出。vaEndPicture 报 operation failed -5，随后挂在 poll 循环。
- HEVC 全 Intra（-g 1）：能编，但码率高数倍，不实用。
- HEVC 解码：正常。

### 已试过、没用的路
- 换 Mesa 26.2.7（含上游 DPB 修复 c963b6c8）：HEVC 帧间仍失败。
- 换 26.3.x：路死了（系统保留 26.1.6）。
- 不要盲目换 Mesa/主机驱动/dxgkrnl 版本。

### 结论
Mesa D3D12 VA-API 在 Microsoft Basic Render Driver（1414:008e）上不支持 HEVC 帧间编码，是驱动层缺口，不是飞牛认卡问题。建议上游报 issue，等新版 Mesa 修。H.264 不受影响，可作转码主力。

### 复现命令（Jellyfin 容器内 ffmpeg）
```
/usr/lib/jellyfin-ffmpeg/ffmpeg -vaapi_device /dev/dri/card1 -i <4K mkv> -ss 60 -t 5 -vf 'format=nv12,hwupload' -c:v hevc_vaapi -bf 2 -f null -
```
预期：error code -5，0 帧。

---

## 二、飞牛专属：认卡补丁与崩溃修法（供飞牛官方/社区参考，非开源上游）

### 2.1 libhwinfo 补丁（界面认卡）
- 问题：飞牛系统设置、仪表盘显示 GPU 为 n/a。根因在 `/usr/trim/lib/libhwinfo.so.0.8`：GPU 厂商注册表 PCI 分支只注册 amd/intel/nvidia（match 0x1002/0x8086/0x10de），1414 没有 node，压根没进枚举。
- 改法：文件偏移 0x20e50（amd 的 match），29 字节原地覆盖，新逻辑 vendor==0x1002 || vendor==0x1414。槽到 0x20e70 共 32 字节。
- 基线 md5：f891477599856712c735c9b6d20aad3a → 打后 cfc7e5c3abe08aaa122ab625a3dbc6a0。
- 备份：`/usr/trim/lib/libhwinfo.so.0.8.bak-309`。回退：拷回 + 重启 resmon_service。
- 验证：重启 resmon 后 verify-gpu-vec.py：gpu vector count=1，[0] 8735:1414:008e，vendor 'Microsoft Corporation'，device 'Basic Render Driver'，GATE OPEN。
- 残留：ram/temp/engine 仍 0（走不到 AMD stat 回调），显存与占用率不准；仪表盘利用率 0%、显存 0 B（测不到，不是没调用）。
- 脚本：`patch-libhwinfo-1414.py`（支持 --check-only/--revert）、`verify-gpu-vec.py`。位置：VM `/vol1/1000/mesa-build/`，本地 `~/workspace/.work-sgj/309/`。

### 2.2 mediasrv 1c-2 补丁（选中关 C-3）
- 问题：mediasrv 认卡三关里厂商白名单不过，selectedGpuList 恒空。
- 真门：两个 unordered_set<u16>——厂商门 {0x8086,0x1002,0x10de}、类门 {0x0300,0x0302,0x0380}。1414:008e class=0x0302，类门本来就过，唯一卡点厂商门。子系统 0000:0000 从未被读。
- 改法（变体 1c-2，五处）：厂商集扩为 {8086,1002,10de,1414} + 类型判定改 bit4 测试。
  - 0xc9a52：41bbde100000 → 41bbde101414
  - 0xc9a5e：6644899dd4efffff → 9044899dd4efffff
  - 0xc9a6d：488d95d6efffff → 488d95d8efffff
  - 0xf8369：6681b8e6faffffde10 → 66f780e6faffff1000
  - 0xf8373：94 → 95
- 结果 md5：45d70dcd7ef4778d4365eb263a3b6ab8。备份：`/vol1/1000/mesa-build/mediasrv.bak.20261126-182136`。
- 验证：配 enable:true + selectedGpuSequence:1 后配置保留，selectedGpuList=[{sequence:1,vendorId:5140,deviceId:142}]，日志持续「gpu enable: true, selected sequence list: [1]」，gpu in working 持续出现。C-3 已解除。
- 另：mediasrv 重启后 device 名从 '' 变成 'Basic Render Driver'（从 gpu_device_info.json 读到），首选GPU 下拉才出现该卡。

### 2.3 崩溃修法：LD_PRELOAD 拦 dlclose
- 问题：mediasrv 每检测周期 dlopen→vaInitialize→vaTerminate→dlclose 整条 D3D12 栈，某库工作线程在代码页卸载后还在跑，退出跳进未映射地址 SIGSEGV。服务每 ~5 秒崩一次，5 分钟 30 次重启。
- 修法：`nodlclose.so`（dlclose 直接 return 0），写入 systemd drop-in `/etc/systemd/system/mediasrv.service.d/d3d12.conf`（Environment=LD_PRELOAD=...）。
- 结果：服务连续运行 8 分钟+、0 SEGV、0 重启，状态 active。冒烟通过（Jellyfin 内星际穿越 4K 截 10 秒转 H.264 -bf 0，exit=0）。
- 源码：`~/workspace/.work-sgj/nodlclose.c`；产物：`/vol1/1000/mesa-build/nodlclose.so`。

### 2.4 其他配套
- by-path 持久化：`dri-bypath.service`（oneshot，Before=mediasrv.service，已 enable），开机重建 /dev/dri/by-path 软链（-card→card0、-render→card1）；mediasrv 加 drop-in bypath.conf；dxgkrnl 开机加载 `/etc/modules-load.d/dxgkrnl.conf`。
- GPU-PV 基线：主机 GTX 1050 分区（Min 128MB/Max 4GB），VM 内 dxgkrnl DKMS、/dev/dxg 在，D3D12 三库 + NVIDIA UMD 三文件在 /usr/lib/wsl/lib/，vainfo 通（Mesa 26.1.6 D3D12 GTX 1050），环境变量持久化 /etc/profile.d/d3d12-vaapi.sh。
- 内存：2026-11-26 23:0x 飞牛 VM 由 16G 改 8G（固定内存，GPU-PV 要求），验过 GPU 与全部服务正常。

---

## 三、文件清单（都在 VM /vol1/1000/mesa-build/ 与本地 ~/workspace/.work-sgj/）

| 文件 | 位置 | 说明 |
|---|---|---|
| patch-libhwinfo-1414.py | mesa-build/，.work-sgj/309/ | libhwinfo 29 字节补丁脚本 |
| verify-gpu-vec.py | mesa-build/，.work-sgj/309/ | 验 GPU 向量 count |
| resmon-gpu-gate-20261126.md | .work-sgj/309/ | #309 定稿报告 |
| libhwinfo-1414-result.txt | mesa-build/ | GATE OPEN 验证结果 |
| mediasrv 1c-2 补丁脚本 | mesa-build/1c2/ | 308 方案与补丁 |
| 1c2-result.txt、1c2-crashfix-result.txt | mesa-build/ | 补丁与崩溃修法结果 |
| nodlclose.c、nodlclose.so | .work-sgj/、mesa-build/ | 拦 dlclose |
| tangwake.exe（Go 唤醒工具） | mesa-build/、PC 中枢工具/ | 与 GPU 无关，另案 |
| route2a-result.txt | mesa-build/ | 路线 2a 实测失败记录 |

---

## 四、建议的回馈动作

1. **Mesa 上游报 issue（最优先）**：用第一节的复现命令与日志报 HEVC VA-API 在 D3D12 + 1414:008e 上 error -5，附 Mesa 26.1.6 与 26.2.7 均失败。等上游修。
2. **飞牛官方/社区**：把第二节的 libhwinfo 与 mediasrv 发现（厂商门硬编码、device 名为空导致下拉 N/A、dlclose 崩溃）整理成反馈，供官方修认卡与稳定性。
3. **Jellyfin 绕开已上线**：容器 jellyfin（8096），4K 转 H.264 VA-API 实测 1.23x 实时；设置向导待机主做（建管理员、媒体库 /media、转码选 VA-API、设备 /dev/dri/card1、只勾 H.264 不勾 HEVC）。

---

*注：PC 桌面「回馈上游」文件夹已查，不存在（2026-11-27 03:38 实查）。本文档存于 ~/workspace/your_files/GPU回馈上游整理-20261126.md，机主定去向后按此投递。*
