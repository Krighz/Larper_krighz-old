# Larper_krighz v1.0.0

First release of **Larper_krighz** — a performance-tuned fork of VIctory with a native Rust launcher (`larp-launcher.exe`) and optimized D3D12.X runtime (`larp.exe`).

## Highlights
- **Native Rust Launcher (`larp-launcher.exe`):** `eframe`/`egui` desktop UI with `Dark` / `White` / `Cream` themes, bottom quick-settings dock, 2-column Settings menu, searchable Advanced Settings, and Live Log viewer.
- **DXR 1.1 `bvh::build` Optimizations:** Fence-retired transient RT slab allocator, contention-guarded persistent `RtPool`, batched `blocks()`/`map()` lookups, hoisted `live()` uploads, coalesced UAV barriers, and prebuild caches.
- **CPU & Submission Optimizations:** Opt-in `LARP_FRAME_PROFILE_RECORD` gating, 8-thread `subrender` SMT tuning, TLS-batched draw/dispatch counters, `heapfeed` superseded-write pruning & `copy_send_to`, `mirror_now_batch` / `unmake_shown_batch` / `tried_batch`, and lock-free `mips::submission()`.
- **Stability & Visual Fixes:** XMA audio lock-split, `v_interp_p2_f16` upper/lower half interpolation fix, and 12 GB VRAM tuning (`LARP_MIPS_CAP_MB`, `LARP_ALIAS_SHARE=1`).

## Contents
- `larp.exe` — Compatibility runtime
- `larp-launcher.exe` — Native desktop launcher
- `shader-replace/` — Compiled replacement shaders (if present)
- `README.md` — Documentation & setup guide
