# Mesa Issue: HEVC (H.265) VA-API encoding fails on D3D12 with Microsoft Basic Render Driver (1414:008e)

## Summary
HEVC (H.265) VA-API hardware encoding fails on the D3D12 backend when using a Microsoft Basic Render Driver (PCI 1414:008e, Hyper-V GPU-PV virtual GPU). The encoder returns error code -5 (`Input/output error`) and produces zero frames. H.264 VA-API encoding works fine on the same setup. This is a D3D12 VA-API driver limitation, not a hardware recognition issue.

## Environment
- **GPU**: Microsoft Basic Render Driver (PCI vendor 0x1414, device 0x008e), via Hyper-V GPU Partitioning (GPU-PV). Host GPU is NVIDIA GeForce GTX 1050 (4GB), partitioned to the VM (Min 128MB / Max 4GB).
- **VM**: Hyper-V Generation 2, 3 vCPU, 8GB RAM (fixed), Debian-based (fnOS).
- **Mesa**: 26.1.6 (also tested 26.2.7, same failure).
- **VA-API**: D3D12 backend (`LIBVA_DRIVER_NAME=d3d12`, `GALLIUM_DRIVER=d3d12`, `MESA_LOADER_DRIVER_OVERRIDE=vgem`).
- **Device nodes**: `/dev/dri/card0` (display), `/dev/dri/card1` (render), `/dev/dxg` present. `vainfo` reports Mesa 26.1.6 D3D12 GTX 1050.
- **FFmpeg**: Jellyfin-ffmpeg (bundled with Jellyfin container), also tested system ffmpeg.

## Reproduction
```bash
/usr/lib/jellyfin-ffmpeg/ffmpeg -vaapi_device /dev/dri/card1 \
  -i <4K_H264_or_HEVC_input.mkv> -ss 60 -t 5 \
  -vf 'format=nv12,hwupload' -c:v hevc_vaapi -bf 2 -f null -
```

## Observed behavior
```
[vost#0:0/hevc_vaapi @ 0x...] [enc:hevc_vaapi @ 0x...] Error submitting video frame to the encoder
[vost#0:0/hevc_vaapi @ 0x...] [enc:hevc_vaapi @ 0x...] Error encoding a frame: Input/output error
[vost#0:0/hevc_vaapi @ 0x...] Task finished with error code: -5 (Input/output error)
[out#0/null @ 0x...] video:0KiB audio:516KiB subtitle:0KiB other streams:0KiB global headers:0KiB muxing overhead: unknown
frame=    0 fps=0.0 q=0.0 Lsize=N/A time=N/A bitrate=N/A speed=N/A
```

Zero video frames are produced. The encoder fails on the first frame submission (`vaEndPicture` reports operation failed, -5).

## What works
- **H.264 VA-API** (`h264_vaapi`, `-bf 0`): Works. 4K source (3840x2160, e.g. Interstellar) transcodes at ~1.1x–1.23x real-time. Note: `-bf 0` is required; B-frame encoding (`bf > 0`) fails for H.264 as well.
- **HEVC all-Intra** (`-g 1`): Encodes, but bitrate is several times higher than inter-frame, not practical.
- **HEVC decoding**: Works normally via VA-API.

## What does NOT work
- **HEVC inter-frame encoding** (`hevc_vaapi` with B-frames or default GOP): Fails with error -5 on every attempt.
- **Mesa 26.2.7** (which includes upstream DPB fix c963b6c8): Same failure. Upgrading Mesa did not resolve it.
- **Mesa 26.3.x**: Not tested (upgrade path unavailable in this environment).

## Expected behavior
HEVC VA-API encoding should produce inter-frame encoded output on the D3D12 backend, as H.264 does, or the driver should report HEVC encoding as unsupported via VA-API capabilities so applications can fall back gracefully.

## Additional notes
- The GPU is correctly recognized by the system (PCI 1414:008e, vendor Microsoft Corporation, device "Basic Render Driver"). This is not a device enumeration issue.
- The failure occurs in the D3D12 VA-API encoder path (`vaEndPicture` → operation failed -5), suggesting the D3D12 backend does not implement or does not correctly handle HEVC inter-frame encoding for this virtual GPU.
- H.264 B-frame encoding also fails on this backend, which may share a root cause (inter-frame / reference-frame handling in D3D12 VA-API).

## Request
Please confirm whether HEVC VA-API encoding is expected to work on the D3D12 backend with a Microsoft Basic Render Driver (Hyper-V GPU-PV), and if so, what is needed to fix the -5 error. If it is a known limitation, please document it so applications can detect and fall back to H.264 or software encoding.
