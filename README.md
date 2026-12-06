# Larper_krighz

**Larper_krighz** is a performance-optimized fork of [VIctory](https://github.com/Marvisak/VIctory), a native Rust Xbox Series → Windows D3D12.X compatibility runtime (`larp`) paired with a minimalist native desktop launcher (`larp-launcher`), tuned for **12 GB GPUs** (e.g., RTX 3060) and **6-core / 12-thread CPUs**.

> **This repository contains no game files, code, or assets.** You must supply your own copy of the game. It is not affiliated with or endorsed by the game's developer or publisher.

---

## Launcher Showcase

![Larper_krighz Launcher](docs/launcher-preview.jpg)

Built in pure native Rust (**`eframe` / `egui`**) with zero Electron or WebView bloat:
- **Three-Mode Theme Switcher (`Dark` / `White` / `Cream`):** Restyles opaque UI chrome while keeping the Home artwork untouched.
- **Bottom Quick-Settings Dock:** Instant controls for **Resolution**, **Ray Tracing (DXR)** toggle, **Upscaler & Mode** (DLSS / FSR), **Console Profile** (`Series S (12 GB)` / `Series X` / `Custom`), **Live Log**, and one-click **Play**.
- **Clean 2-Column Settings Menu & Advanced Inspector:** Sliders for graphics/streaming options plus a searchable **Advanced Settings** view for `LARP_*` environment variables with instant atomic auto-save.

---

## Key Optimizations & Fixes

### DXR 1.1 & `bvh::build` Pipeline
- **Fence-Retired Transient RT Slab Sub-Allocator (`rt.rs`):** Replaces per-call transient `INPUT` / `SCRATCH` / `POST_BUILD` D3D12 buffer allocations with pooled 256-byte-aligned UAV chunks.
- **Contention-Guarded Persistent `RtPool` (`rt.rs`):** Persistent worker pool (`>= 8` entries) with an `AtomicBool` busy guard so concurrent recording threads fall back cleanly without lock contention.
- **Batched `blocks()` & `map()` Lookups + `range_at` Fast-Path:** Acquires `blocks()` and `map()` once per batch and drops `blocks()` before any `bvh::*` hook.
- **Hoisted TLAS `live()` Uploads & Coalesced UAV Barriers:** Uploads `live()` tables once per batch, caches `decode` pipeline/root bindings, and coalesces redundant `uav_barrier()`s.
- **Prebuild Info Caches (`TLAS_PREBUILD_CACHE` / `BLAS_PREBUILD_CACHE`):** Eliminates repeated `GetRaytracingAccelerationStructurePrebuildInfo` driver calls.

### CPU Recording & Submission Path
- **Opt-In `Bucket::Record` Profiling (`LARP_FRAME_PROFILE_RECORD`):** Coarse frame/submit/BVH telemetry remains enabled (`LARP_FRAME_PROFILE=1`), while per-call `Instant::now()` timing across ~200k command-list calls/frame is gated behind `LARP_FRAME_PROFILE_RECORD=1` (default off).
- **8-Thread `subrender` SMT Tuning & Background Priority:** Defaults to 8 recording threads on `subrender` while keeping background pipeline compiler workers at `THREAD_PRIORITY_BELOW_NORMAL`.
- **TLS-Batched Draw/Dispatch Counters & `ListState`:** Eliminates per-draw `Mutex<draw::State>` locking and global atomic cache-line bouncing (`DRAWS`, `DRAWN`, `DISPATCHES`, `DISPATCHED`).
- **`heapfeed::send` & `copy_send_to` Optimization:** Prunes superseded overlapping heap copies, coalesces contiguous ranges, avoids per-item COM `AddRef`/`Release` clones, and uses an $O(N \log N)$ sort-and-sweep non-overlap check.
- **Batched Descriptor & Event Synchronization:** `mirror_now_batch`, `unmake_shown_batch`, `texevents::tried_batch`, and lock-free `mips::submission()` fast path.

### Visual & 12 GB VRAM Fixes
- **Audio XMA Lock-Split (`audio.rs`):** Splits mixer/decoder locking in `larp-hle` to eliminate audio stalls.
- **FP16 Interpolation Fix (`v_interp_p2_f16`):** Preserves upper/lower 16-bit halves (`op_sel[3]`) with `omod` and `clamp` applied accurately.
- **12 GB VRAM Management:** Configurable idle mip cap (`LARP_MIPS_CAP_MB`, default `1024` MiB) and `LARP_ALIAS_SHARE=1` in the `Balanced12Gb` preset.

---

## Quick Start & Usage

1. Place `larp-launcher.exe` in your runtime folder alongside `bin/larp.exe` (and `bin/shader-replace/` if used).
2. Run `larp-launcher.exe`, select your game directory (`game_scarlett_master.exe`), choose your **Resolution**, **Upscaler**, and **Console Profile** (`Series S (12 GB)` recommended for 12 GB GPUs; for **Series X** on 12 GB GPUs, set `stream_budget = 3500` in `options.ini`), and click **Play**.

### Configuration Files & Key Environment Variables
- **`options.ini`:** `frame_rate` (`30` / `40` / `60`), `stream_budget` (`default` or MB cap such as `3500`).
- **`data/<title_id>/settings.ini`:** Managed automatically by the launcher UI and in-game menu.
- **Useful `LARP_*` env vars:**
  - `LARP_FRAME_PROFILE=1` (default `1`) / `LARP_FRAME_PROFILE_RECORD=1` (default `0`)
  - `LARP_SUBRENDER_WORKERS` / `LARP_SUBRENDER_THREADS` (`5..=8`, default `8`)
  - `LARP_MIPS_CAP_MB` (default `1024`, `0` = budget-only)
  - `LARP_ALIAS_SHARE=1` (share alias-pool pages on 12 GB cards)

---

## Building From Source

Requirements: Windows 10/11 x64, Rust toolchain (pinned in `rust-toolchain.toml`), a C++17 compiler (MSVC), and `dxc` (Windows SDK / `DXC` env var / `PATH`).

```powershell
cargo test --workspace
cargo build --release -p larp -p larp-launcher
```

---

## Credits

- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and contributors (GPL-3.0-or-later) — upstream base.
- **[XCL](https://github.com/ivall/xcl)** by ivall and contributors (GPL-2.0-only) — reference for title behavior.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
