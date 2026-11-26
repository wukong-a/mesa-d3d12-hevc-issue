# Mesa D3D12 VA-API HEVC issue

HEVC (H.265) VA-API hardware encoding fails on Mesa D3D12 with Microsoft Basic Render Driver (Hyper-V GPU-PV, PCI 1414:008e). H.264 works; HEVC inter-frame returns error -5.

This repo publishes the findings because filing to Mesa upstream (freedesktop GitLab) was blocked by sign-in. The full issue text is in `Mesa-HEVC-VAAPI-issue.md`. The fnOS GPU recognition patches and background are in `GPU-feedback-fnos.md`.

- Upstream: Mesa (gitlab.freedesktop.org/mesa/mesa), D3D12 VA-API backend.
- Environment: Hyper-V GPU-PV VM, GTX 1050 partitioned, Microsoft Basic Render Driver 1414:008e, Mesa 26.1.6 (also 26.2.7), Debian-based fnOS.
- H.264 VA-API: works (~1.1x-1.23x real-time for 4K).
- H.265 VA-API inter-frame: fails, error -5, 0 frames.
