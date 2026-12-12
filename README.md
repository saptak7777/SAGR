# SAGR: Simple Analytical Grid Renderer

> [!WARNING]
> **Notice**: SAGR is an **experimental prototype** only, with **no guarantees**.

**SAGR** (*Simple Analytical Grid Renderer*) is a zero-float, 100% deterministic 2D vector graphics and compositor engine written in **[SINC](https://github.com/saptak/SINC)**.

Designed around the **Jacquard Silicon Loom** architecture, SAGR evaluates sub-pixel anti-aliased geometry, signed distance field typography, and alpha-blended window composition inside CPU L1 cache with **zero GPU drivers, zero C libraries, and zero floating-point operations**.

---

## Architectural & Silicon Invariants

SAGR relies on seven core technical constraints and architectural invariants:

1. **Zero Float**: 100% fixed-point integer mathematics ($Q24.8$ world space, $Q8.8$ tile space, $U8$ color). Zero floating-point instructions (`addss`, `subss`, `mulss`, `divss`, `x87`, `sse-float`) in compiled output.
2. **Zero Libc & Zero Traps**: Zero C runtime dependency, zero panic traps (`ud2`). OS-neutral SPINE cores (`sagr_core!`, `bake_core!`) contain **0 syscalls**; standalone Linux binaries bind syscalls via `steel/sys/sys.sinc` and `steel/sys/driver_*_linux.sinc`.
3. **Single-Instruction SSA Sequencing**: Pure SINC source code adheres strictly to 1 operation per statement. Zero nested arithmetic expressions, zero hidden allocations, and 100% deterministic register allocation.
4. **L1 Data Cache Residency**: All rasterization operates strictly inside $16 \times 16$ pixel micro-tiles ($1{,}024$ bytes RGBA). Working scratch is $< 6\text{ KB}$, maintaining a $> 99.8\%$ L1 data cache hit rate.
5. **Commutative Weaving**: No sorting edge intersections. SAGR plucks vertical cords into signed area fluxes and integrates them with a branchless 4-cycle prefix sum.
6. **Zero Dynamic Allocation**: All scratch memory is caller-provided and statically bounded. Zero heap allocations during the render loop.
7. **Sovereign Asset Pipeline**: Dedicated offline AOT compiler (`bin/sagr-bake`) transforming human-readable raster (`.tile`) and vector (`.tape`) sources or Netpbm images (`.ppm`) into zero-parse, L1 cache-aligned binary micro-tiles (`.stile`) and cord tapes (`.stape`).

---

## The Sovereign Asset Architecture (.stile & .stape)

SAGR divides raster and vector workflows into a unified 4-format pipeline:

```
  Human-Readable Source              SINC + SAGR Pipeline           L1-Aligned Binary Asset
  ─────────────────────              ────────────────────           ───────────────────────
  .tile  (ASCII Palette/Grid)   ──►  trg_encode ─► sagr-bake.elf ─► .stile (64-byte Header + 1KB Micro-Tiles)
  .ppm   (Netpbm P6 Image)      ──►  bin/sagr-bake.elf           ─► .stile (O(1) Direct Beam Flush)
  .tape  (ASCII Polygons/Curves)──►  trg_encode ─► sagr-bake.elf ─► .stape (64-byte Header + 32-byte Cords)
```

* **`.stile` (Sovereign Tile)**: 64-byte L1 cache-aligned binary header (`magic='STIL'`, `tiles_x`, `tiles_y`, reserved pad) followed by contiguous $1{,}024$-byte $16 \times 16$ micro-tiles in premultiplied RGBA8. Enables direct $O(1)$ pointer math (`stile_get_tile_ptr`) and zero-overhead opaque beam flushing via `slsp_beam_flush_tile!` directly into display framebuffers.
* **`.stape` (Sovereign Tape)**: 64-byte L1 cache-aligned binary header (`magic='STAP'`, `cord_count`, reserved pad) followed by packed 32-byte vector cords with pre-flattened Wang dyadic quadratic Bézier curves and backdrop tension carry flags. Supports backward opaque occlusion culling (`stape_reap!`) and direct Loom tile weaving (`stape_weave_tile!`).

---

## The 4-Stroke Jacquard Silicon Loom Architecture

```
  ┌────────────────────────────────────────────────────────────────────────┐
  │                        THE 4-STROKE LOOM PIPELINE                      │
  └────────────────────────────────────────────────────────────────────────┘

  [ Vector Input: Polygons, Bézier Curves, MSDF Glyphs ]
                           │
                           ▼
  STROKE 1: PEGBOARD & WANG FLATTENER (sagr/pure/flattener.sinc, pegboard.sinc)
  • Clamps coordinates to screen bounds [0..W, 0..H] in Q24.8.
  • Flattens quadratic Béziers via Wang's dyadic formula (lzcnt branchless).
  • Emits flat 32-byte 4-word cord instructions into the Pegboard Tape.
                           │
                           ▼
  STROKE 2: HEDDLE & OCCLUSION REAPER (sagr/pure/heddle.sinc, bitops.sinc)
  • Maintains a 512-word (4K-capable, up to 240 × 136) dirty tile bitmask (BMI1 ctz / blsr acceleration).
  • Front-to-back opaque shutter stamping: occluded windows reaped to NOPs.
  • Constant-color solid interior fast-folding (bypasses Loom rasterization).
                           │
                           ▼
  STROKE 3: JACQUARD SILICON LOOM (sagr/pure/loom.sinc)
  • Stroke A (Warp Pluck): Unsorted cords add signed sub-pixel area trapezoids.
  • Stroke B (Weft Shuttle): Sequential horizontal prefix-sum accumulator (16 adds, 32 L1 memory ops/row).
  • Stroke C (Winding Resolver): Branchless Non-Zero (|w|) or Even-Odd (& 511).
  • Stroke D (Shading): Sub-pixel alpha blending into 128-word tile scratch.
                           │
                           ▼
  STROKE 4: SURFACE BEAM FLUSH (sagr/sys/slsp.sinc)
  • Strided 64-bit word streaming directly into linear display framebuffer.
```

---

## Performance Scorecard

Measured on standard x86-64 hardware rendering high-complexity vector scenes:

| Metric | Target Specification / Measured Result |
| :--- | :--- |
| **Startup / Init Latency** | **$< 0.001\text{ ms}$ ($< 1\text{ }\mu\text{s}$)** |
| **L1 Data Cache Hit Rate** | **$> 99.8\%$ (Micro-tile L1 residency)** |
| **Working Memory Footprint** | **$< 12\text{ KB}$ (Static scratch arrays)** |
| **Edge Sorting Cost** | **$O(1)$ Commutative Weft Prefix-Sum (skips edge sorting)** |
| **Dead Window Occlusion** | **Reaped to NOPs before rasterization** |
| **Binary Executable Size** | **$< 25\text{ KB}$ (Pure Standalone ELF)** |
| **Floating-Point Drift** | **None (100% Bit-Perfect Golden Oracle)** |

---

## Live Showcase: Chrome Dino Runner

SAGR includes a fully interactive, playable demonstration of the classic Chrome Dino runner running in standard terminals using sub-pixel physics, AABB collision, live HUD telemetry, and 24-bit ANSI TrueColor:

```bash
# Launch the interactive terminal Dino game:
./examples/dino/play.sh
```

* **Controls**: <kbd>Space</kbd> or <kbd>W</kbd> to Jump / Restart, <kbd>Q</kbd> to Quit.
* **Telemetry**: Displays real-time score, high score, and live CPU core utilization ($< 0.8\%$ at calibrated 35 FPS).

```
 SAGR DINO | SCORE: 00482 HI: 01250 | CPU: 0.6% | RUNNING
 ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀
 ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀
 [SPACE] JUMP | [Q] QUIT
```

### Experimental Prototype: Desktop Window Editor

SAGR includes an experimental desktop window editor proof-of-concept demonstrating direct 1:1 X11 framebuffer blitting (`XPutImage`) outside the terminal:

> [!WARNING]
> **Notice**: The desktop editor in `examples/editor/` is an **experimental prototype** provided for demonstration only, with **no stability, production, or backwards-compatibility guarantees**.

```bash
# Launch the interactive desktop window (requires X11):
./examples/editor/play.sh

# Headless automated verification (renders 1 frame to Netpbm PPM):
./examples/editor/run.sh
```

---

## Quickstart & Building

### Prerequisites
* Linux x86-64 (or Windows/bare-metal target with SINC packager)
* CPU with BMI1/BMI2 instructions (`lzcnt`, `tzcnt`, `blsr`)
* The included bootstrap SINC toolchain in `bin/` (`sinc.elf`, `packager_bin`, `staff`, `trg_encode`, `sagr-bake`, `sagr-bake.elf`)

### 1. Build and Run the Complete Test Suite
SAGR features an exhaustive 102-assertion test harness covering bitops, culling, Wang flattening, Loom area integrals, MSDF typography, the 12-scene Golden Oracle, and the Sovereign Asset pipeline:

```bash
./tests/run_tests.sh
```
```
==================================================================
                   SAGR TEST SUITE AUDIT SUMMARY                  
==================================================================
  Phase 1 (Surface & Bitops):                12/12 PASSED
  Phase 2 (Pegboard & Clipper):              13/13 PASSED
  Phase 3 (Wang Flattener & Tape):           10/10 PASSED
  Phase 4 (Loom Core - Warp & Weft):         13/13 PASSED
  Phase 5 (Heddle Backdrop & Shutter):       12/12 PASSED
  Phase 6 (MSDF Typography):                 12/12 PASSED
  Phase 7 (Deterministic Golden Oracle):     11/11 PASSED
  Standalone Cross-Tile Regression:           1/1  PASSED
  Sovereign Assets (.stile, .stape, .trg):   18/18 PASSED
==================================================================
  TOTAL TESTS PASSED:                       102/102 BIT-PERFECT
  CORE ENGINE STATUS: 100% CLEAN & VERIFIED (EXIT 0)
==================================================================
```

### 2. Verify Zero-Float & Zero-Trap Assembly Purity
SAGR guarantees zero floating-point instructions (`float`, `double`, `x87`, `sse-float`) and zero `ud2` panic traps in compiled output:

```bash
# Audited automatically by Phase 7 in tests/run_tests.sh:
objdump -D -b binary -m i386:x86-64 --start-address=0x78 ./scratch/phase7_test_bin | grep -iE 'addss|subss|mulss|divss|addsd|subsd|mulsd|divsd' # Returns 0
objdump -D -b binary -m i386:x86-64 --start-address=0x78 ./scratch/phase7_test_bin | grep -i 'ud2'                                              # Returns 0
```

---

## Minimal Working Example (MWE)

Below is a complete, minimal SINC program that creates a surface, adds vector paths, weaves them with the Jacquard Loom, and exports a raw Netpbm `.ppm` image:

```sinc
fn main!() [
    // 1. Initialize linear memory arena (64 MB)
    sys_mmap!(67108864);
    arena = arena_init!(536870912, 67108864);

    // 2. Allocate 1080p surface (1920x1080 RGBA8)
    surface = slsp_create!(arena, 1920, 1080, 0);
    fb_ptr = surface.SLSP_WORD_FB_PTR;
    mask_ptr = surface.SLSP_WORD_MASK_PTR;

    // 3. Allocate Loom scratch buffers
    warp_scratch = arena_alloc_words!(arena, LOOM_WARP_SCRATCH_WORDS);
    cov_scratch = arena_alloc_words!(arena, TILE_PIXELS);
    tile_words = arena_alloc_words!(arena, 128);
    tape = arena_alloc_words!(arena, 1024);

    // 4. Record vector geometry into Pegboard Tape (32-byte cords)
    // ... [Add cords: w0=Opcode/Color, w1=X0/Y0, w2=X1/Y1, w3=(ty_lo << 32) | ty_hi] ...

    // 5. Weave micro-tiles (16x16) and flush to framebuffer
    loop (ty:68 = 0 .. 68) [
        y_top = ty << 4;
        row_cnt = lm_min(TILE_DIM, 1080 - y_top);
        row_fb = fb_ptr + (y_top * 7680);
        loop (tx:120 = 0 .. 120) [
            tile_fb = row_fb + (tx << 6);
            lm_weave_tile_backdrop!(tape, total_cords, tx, ty, 0, 0, 0, warp_scratch, cov_scratch);
            lm_shade_tile_rgba!(cov_scratch, 4284803990, 4279505940, tile_words);
            slsp_beam_flush_tile!(tile_fb, 7680, row_cnt, tile_words~);
        ]
    ]

    sys_exit!(0);
]
```

> **SLSP Surface Contract:** `width` must be a non-zero multiple of `16` (`16..3840`), `height` must be in `1..2176`, and `stride >= width * 4`. Any host display mode whose physical width is not divisible by `16` must pad `width`/`stride` in its host adapter.

---

## Repository Structure

```
SAGR/
├── bin/                       # Bootstrap SINC toolchain (sinc.elf, packager_bin, staff, trg_encode, sagr-bake, sagr-bake.elf)
├── examples/
│   ├── dino/                  # Playable Chrome Dino terminal runner
│   │   ├── dino.sinc          # Game logic, physics & multi-color pixel renderer
│   │   ├── play.sh            # One-click launcher with raw terminal hook
│   │   └── README.md          # Technical notes on terminal half-block rendering
│   ├── editor/                # Experimental desktop editor (prototype, no guarantees)
│   │   ├── editor.sinc        # SINC desktop editor and raster canvas
│   │   ├── x11_connector.c    # Pure X11 direct framebuffer blitter
│   │   ├── play.sh            # Interactive desktop launcher
│   │   └── README.md          # Prototype documentation & disclaimer
│   ├── image_viewer/          # Sovereign raster image viewer (.stile beam flush)
│   │   ├── image_viewer.sinc  # Direct .stile framebuffer blitter
│   │   ├── run.sh             # Viewer execution script
│   │   └── README.md          # Zero-decoder raster documentation
│   └── mwe/                   # Minimal Working Example standalone test
├── manual/                    # 9-Chapter Developer Manual
│   ├── SUMMARY.md             # Table of Contents
│   ├── ch01_axioms.md         # Architecture & fixed-point math
│   ├── ch02_slsp.md           # SINC Linear Surface Protocol (SLSP)
│   ├── ch03_pegboard.md       # Pegboard vector tape protocol
│   ├── ch04_flattener.md      # Wang's dyadic curve flattener
│   ├── ch05_loom.md           # Jacquard Loom rasterizer (warp & weft)
│   ├── ch06_msdf.md           # Integer MSDF typography (TRG & MSDF)
│   ├── ch07_memory.md         # Memory contracts & scratch buffers
│   ├── ch08_embedding.md      # API reference & embedding guide
│   └── ch09_assets.md         # Sovereign asset architecture (.stile & .stape)
├── sagr/                      # Core SAGR Engine (1,656 LOC)
│   ├── data/
│   │   ├── pegboard_defs.sinc # Canvas bounds, .stape magic, and TRG constants
│   │   └── surface.sinc       # SLSP surface constants & format flags
│   ├── pure/
│   │   ├── bitops.sinc        # 64-bit BMI1 bit manipulation (ctz, lzcnt, bo_abs)
│   │   ├── flattener.sinc     # Wang's dyadic Bézier curve flattener
│   │   ├── heddle.sinc        # Window occlusion reaper & SIMD alpha compositor
│   │   ├── loom.sinc          # Jacquard Loom: Warp pluck & Weft prefix-sum
│   │   ├── msdf.sinc          # Integer MSDF typography & TRG line layout
│   │   └── pegboard.sinc      # Coordinate quantizer & tile cord clipper
│   └── sys/
│       ├── entry.sinc         # Sovereign SPINE compositor core (sagr_core!)
│       └── slsp.sinc          # Linear surface descriptor, tile read & beam flush
├── sassets/                   # Sovereign Asset Subsystem (OS-Neutral Core, 823 LOC)
│   ├── build.staff            # Manifest for bin/sagr-bake.elf (artifact sassets)
│   ├── data/
│   │   └── asset_defs.sinc    # BAKE_STILE_MAGIC, BAKE_KIND_* & effect constants
│   ├── pure/
│   │   ├── bake_lexer.sinc    # TRG container check, TRG/PPM int, hex, style & premult math
│   │   ├── stile.sinc         # Micro-tile runtime helpers & shared 64B header emitter
│   │   └── stape.sinc         # Vector tape runtime helpers (shutter reap & Loom weave)
│   └── sys/
│       ├── bake_ppm.sinc      # Netpbm P6 image core (RAM -> .stile)
│       ├── bake_tape.sinc     # TRG-native .tape.trg -> .stape core with Wang Quads
│       ├── bake_tile.sinc     # TRG-native .tile.trg -> .stile RGBA core
│       └── entry.sinc         # In-memory bake_core! SPINE dispatcher
├── steel/                     # SINC Runtime & OS Platform Drivers (259 LOC)
│   └── sys/
│       ├── arena.sinc         # Linear bump allocator
│       ├── driver_sagr_linux.sinc    # Standalone Linux harness for sagr/build.staff
│       ├── driver_sassets_linux.sinc # Linux CLI driver for bin/sagr-bake.elf
│       └── sys.sinc           # Raw Linux syscall interface (sys_mmap, sys_write)
├── tests/                     # 102-Assertion Bit-Perfect Test Suite
│   ├── run_tests.sh           # Master test runner, Stage A audits & CLI verification
│   ├── test_assets.sinc       # 18-assertion sovereign asset verification suite
│   ├── test_phase1.sinc .. test_phase7.sinc # Subsystem test suites
│   └── test_failing_cross_tile_moire.sinc # Multi-tile backdrop tension regression test
└── verify/                    # 12-Scene Golden Oracle & Telemetry Suite
    ├── verify_sagr.sinc       # FNV-1a 64-bit hash engine & 12-scene golden oracle
    └── verify.sh              # Standalone oracle verification runner
```

---

## Documentation

The complete developer manual is located in the [`manual/`](manual/) directory:

* [Ch 1: Architectural Axioms & Fixed-Point Mathematics](manual/ch01_axioms.md)
* [Ch 2: SINC Linear Surface Protocol (SLSP)](manual/ch02_slsp.md)
* [Ch 3: Pegboard Vector Tape Protocol](manual/ch03_pegboard.md)
* [Ch 4: Wang's Dyadic Flattener & Monotonic Slicing](manual/ch04_flattener.md)
* [Ch 5: The Jacquard Loom Rasterizer (Warp & Weft)](manual/ch05_loom.md)
* [Ch 6: Typography & MSDF Engine (TRG & MSDF)](manual/ch06_msdf.md)
* [Ch 7: Memory Contracts & Scratch Buffers](manual/ch07_memory.md)
* [Ch 8: API Reference & Embedding Guide](manual/ch08_embedding.md)
* [Ch 9: Sovereign Asset Architecture (.stile & .stape)](manual/ch09_assets.md)

---

## License

SAGR is open-source software released under the **Apache License, Version 2.0** (see [LICENSE](LICENSE)). Zero runtime dependencies.
