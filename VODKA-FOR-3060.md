# VODKA for RTX 3060

A personal build of [skuza-oss/vodka](https://github.com/skuza-oss/vodka) for one PC:
RTX 3060 12 GB, Intel Core i5-11400F (6 cores / 12 threads), 24 GB RAM, CachyOS Linux, Proton.

## What differs from upstream

- Based on upstream `main` at `1891845` (2026-12-13).
- 54 open upstream pull requests merged (list below). Each merged cleanly with the others,
  or with a trivial resolution (#1043). PRs that conflicted with these or were already superseded by
  upstream were left out (for example #1057 and #1197, whose changes `main` already has).
- Built with `-C target-cpu=rocketlake` (the i5-11400F) instead of the generic `x86-64-v3`.
  This binary needs a Rocket Lake or newer Intel CPU with AVX-512; it will not start on other CPUs.

## Linux / Proton Experimental

- `linux/run.sh` passes the Linux path of `vodka.exe` to Proton. Proton Experimental's launcher
  rejects the `Z:` form and silently runs nothing. Plain Wine still gets the `Z:` path.
- Proton Experimental does not forward the console to the terminal, so VODKA's log lines only show
  under GE-Proton. Crashes are still written to `crashes.log` in the data folder.
- Local launcher settings used with this build: NTSYNC on, `--card-budget 9000 --stream-budget 3500`,
  `LARP_STREAM_PRESSURE_MARGIN_PCT=5` (upstream #1236), a separate Proton Experimental prefix.

## Driver note

Stay on the NVIDIA **580** driver branch. Upstream issue #1050 shows the 620.85.02 driver removing
the GPU device within minutes of gameplay under Proton, while 580.196.07 runs stable.

## Build

```bash
RUSTFLAGS="-C target-cpu=rocketlake" bash linux/build.sh
```

Output: `target/x86_64-pc-windows-msvc/release/vodka.exe` and `target/shader-replace/`.

## Merged pull requests

- #304 fix(pipeline): keep the warm manifest across launcher toggles and path changes
- #425 perf(shader): reduce DXIL optimization and bitcode writing time
- #430 perf(formats): stream BCPack decode in 8 KiB L1 chunks (+25-40% faster, zero heap allocs)
- #432 perf(gpu): lock-free titleviews::shown, view-level alias index, and release safecopy step elision (port larp #1260)
- #440 perf(gpu): fix words_for TLS shape-cache bypass / double hash and cut descriptor hot-path allocs & div
- #512 perf(hle): wake job workers when the main thread joins an unfinished task graph (LARP_JOIN_WAKE)
- #513 perf(hooks): SysDependency worker wake/sleep through WaitOnAddress instead of events (LARP_JOB_FUTEX)
- #732 perf(gpu): lower default sendprep min_weight so gameplay submissions split early
- #785 perf(pipeline): raise 32GiB worker cap tier 8->12 to match documented scaling
- #949 perf(gpu): make a drain's slots again on a second thread too
- #1043 Fix dual-source blend state and respect minimum LOD on cube maps
- #1073 Keep the 40 FPS frame interval at boot and after display changes
- #1088 perf(shader): vectorize s_buffer_load_dwordx{2,4,8,16} into chunk-by-4 rawBufferLoad
- #1090 gpu: bound the drawn-pipeline history to its newest keys
- #1097 pipeline: reuse the warm manifest across three runtime switches
- #1098 shader: resolve clip and cull channels once per position export
- #1099 gpu: honor the secondary console sampler LOD bias
- #1208 perf(shader): apply Rule::LanePairs to remaining CS_ShadowRenderTiled shaders
- #1210 perf(gpu): raise LATE_MOST to 512 and disable EcoQoS throttling on lander/relay
- #1248 perf(rt): keep the ray-tracing counts buffer in the card's memory outside diagnostics
- #1249 perf(gpu): the heap pass no longer names the slots it makes itself for the next pass
- #1291 perf(gpu): let a frame's other lists go on while the heap pass runs
- #1294 perf(gpu): keep the submit thread from waiting behind a piece's search
- #1296 perf(gpu): raise the title's mip job limits by the frames it misses
- #1329 perf(gpu): skip redundant D3D12 queries during command recording
- #1330 perf(rt): reuse UAV barriers across ray-tracing batch splits
- #1344 Speed up PostFX shader name checks before cache lookup
- #1392 fix(loader): avoid nested faults in VEH clzero fallback and crash unwinder
- #1428 fix(loader): recover a frame batch take when the context pool is empty
- #1464 perf(rt): avoid tree allocations for short build batches
- #1465 perf(rt): batch guarded reads of build headers and triangle fields
- #1474 perf(formats): batch tightly packed linear texture rows up to 64 KiB
- #1475 perf(formats): copy aligned mip tail runs using the swizzle table
- #1503 Batch CPU exposure readbacks behind the submission fence
- #1504 Reuse graphics pipeline replay and blend state
- #1521 Recover warm pipeline hints after corrupt lines
- #1522 Stabilize and reuse merged heap uploads
- #1530 Reduce GPU submission work and report long-frame timings
- #1535 Batch bounded mip readbacks and reduce texture upload work
- #1540 Track VRAM budget excursions and make streaming headroom tunable
- #1541 Report reserved VRAM and trim an idle fixed-tile heap
- #1557 Limit shader workers in Advanced and recheck memory during preparation
- #1559 Separate driver pipeline caches and reuse validated shader data
- #1561 Round NVIDIA point samples for the min/max shadow pyramid
- #1573 Keep separate warm indexes for the water setting and report startup cache misses
- #1583 Opt in to reusing uploaded object ranges after their final release
- #1588 fix(hle): keep the title's idle-priority threads above the driver's background compiler
- #1617 Reduce CPU work decoding warm pipeline manifest keys
- #1626 Reserve the warm pipeline index from complete records
- #1633 gpu: enable even frame pacing by default (LARP_EVEN_PACING)
- #1647 perf(hle,gpu): DirectStorage adaptive staging & worker cap, sharded texevent pool & 60s arena retention
- #1659 Use the real D3D12 layout numbers for barriers on compute list
- #1666 Release idle DLSS features before allocating replacements on mode changes
- #1675 Fix texture compaction thrashing, 16 GB RAM pressure, and hybrid-CPU translator oversubscription

## Stability and streaming additions (2026-12-13)

- **Upstream PR #1163** merged: freed descriptor slots are held until in-flight GPU work finishes, and ResourceHeap t255 loads are guarded. A Linux/Proton NVIDIA user in upstream #1050 cleared early `0x887A0005` hangs with this plus `LARP_ASYNC_COMPUTE=0`.
- **`LARP_IO_DEPTH`** (off unless set; the local launcher uses 16): the number of DirectStorage file reads kept in flight ahead of decoding. Ported from [sliver-exes/vodka-6gb](https://github.com/sliver-exes/vodka-6gb) (GPL-3.0-or-later), where it was `LARP_LAPTOP_IO_DEPTH`. It is runtime-only, so it does not invalidate the pipeline cache.
- Local launcher also sets `LARP_SUBMIT_AHEAD=1` and `LARP_ASYNC_COMPUTE=0`.
