# Chapter 7: Memory Contracts & Scratch Buffers

SAGR operates under a strict **Zero Dynamic Allocation Policy**:
* The core rendering pipeline never calls `malloc`, `free`, `realloc`, or dynamic heap allocators.
* All scratch buffers, tile working areas, and output surfaces are allocated upfront by the caller from a contiguous memory arena.

---

## 1. Scratch Buffer Bounds & Constants

To rasterize and composite micro-tiles, SAGR uses the following scratch buffers:

| Buffer Name | Word Count | Byte Size | Description |
| :--- | :---: | :---: | :--- |
| **`warp_scratch`** | `272` words | $2{,}176\text{ bytes}$ | Holds the 16 Warp Thread columns ($16 \times 16 = 256$) plus the 16 terminal exit-tension slots ($256..271$). |
| **`cov_scratch`** | `256` words | $2{,}048\text{ bytes}$ | Holds the resolved $16 \times 16$ sub-pixel alpha coverage values $\in [0..256]$ (`TILE_PIXELS`; combined with `warp_scratch` as the `512`-word `shutter_mask` in phase 1). |
| **`tile_words`** | `128` words | $1{,}024\text{ bytes}$ | Final packed $16 \times 16$ TrueColor RGBA8 tile ($128$ 64-bit words). |
| **`src_tile`** | `128` words | $1{,}024\text{ bytes}$ | Source tile scratch for translucent `hd_composite_source_over!`. |
| **`backdrop_buf`** | `16` words | $128\text{ bytes}$ | 16-row horizontal tension carry buffer across tiles. |
| **`dirty_mask`** | `512` words | $4{,}096\text{ bytes}$ | Full-screen 4K dirty tile bitset ($32{,}768\text{ bits}$ covers up to `240 × 136`). |

### SINC Constants Definition ([sagr/data/surface.sinc](../sagr/data/surface.sinc)):
```sinc
const TILE_PIXELS             = 256;
const TILE_WORDS              = 128;
const LOOM_WARP_SCRATCH_WORDS = 272;
const SAGR_SCRATCH_WORDS      = 800; // 256 + 272 + 128 + 128 + 16
const SLSP_DIRTY_WORDS        = 512;
```

---

## 2. Arena Sizing Guidelines

When allocating a linear memory arena for an application or compositing pipeline, use the following sizing rule:

$$\text{Total Arena Bytes} = \text{Framebuffer Bytes} + \text{Tape Scratch} + \text{Loom Scratch} + \text{Asset Buffer}$$

### Example: Sizing for 1080p ($1920 \times 1080$, Exact Unpadded)
```sinc
// 1. Framebuffer: 1920 * 1080 * 4 bytes = 8,294,400 bytes (~7.9 MB)
fb_words = 1036800;

// 2. Tape Buffer: Sized for up to 8,192 cords (32 bytes per cord)
tape_words = 8192 * 4; // 32,768 words = 262 KB

// 3. Atomic Core Scratch + Surface Dirty Mask:
scratch_words = SAGR_SCRATCH_WORDS + SLSP_DIRTY_WORDS; // 800 + 512 = 1,312 words = 10.2 KB

// Total minimum arena requirement: ~16 MB
```

---

## 3. L1 Cache Budget Analysis

```
  ┌─────────────────────────────────────────────────────────────┐
  │                 CPU L1 DATA CACHE (32 KB - 48 KB)           │
  │                                                             │
  │  ┌─────────────────────────┐  ┌──────────────────────────┐  │
  │  │ warp_scratch (2,176 B)  │  │ cov_scratch (2,048 B)    │  │
  │  └─────────────────────────┘  └──────────────────────────┘  │
  │  ┌─────────────────────────┐  ┌──────────────────────────┐  │
  │  │ tile + src + bd (2,176 B)│ │ dirty_mask (4,096 B)     │  │
  │  └─────────────────────────┘  └──────────────────────────┘  │
  │                                                             │
  │  TOTAL CORE + MASK STATE: 10,496 Bytes (~10.2 KB)           │
  │  REMAINING L1 CACHE HEADROOM: > 21 KB (> 67% Free)          │
  └─────────────────────────────────────────────────────────────┘
```

Because SAGR's working footprint ($10.2\text{ KB}$) fits well inside the L1 Data Cache, tile rasterization creates **zero cache line evictions to L2/L3 cache**.
