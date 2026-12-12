# Chapter 2: SINC Linear Surface Protocol (SLSP)

The **SINC Linear Surface Protocol (SLSP)** defines the low-level memory layout, surface metadata, and beam-flush operations between SAGR and display hardware.

---

## 1. The 32-Byte Surface Descriptor

Every rendering target in SAGR is represented by a compact, 32-byte linear descriptor packed into 4 64-bit words:

```
Offset   Field                 Word Encoding
────────────────────────────────────────────────────────────────────────────
0x00     SLSP_WORD_DIMS        [ Height:32 | Width:32 ]
0x08     SLSP_WORD_STRIDE_FMT  [ Format:32 | StrideBytes:32 ]
0x10     SLSP_WORD_FB_PTR      Pointer to raw linear framebuffer memory
0x18     SLSP_WORD_MASK_PTR    Pointer to 512-word (4,096-byte) 4K dirty bitmask
────────────────────────────────────────────────────────────────────────────
```

### In SINC Code ([sagr/data/surface.sinc](../sagr/data/surface.sinc)):
```sinc
const SLSP_WORD_DIMS       = 0;
const SLSP_WORD_STRIDE_FMT = 1;
const SLSP_WORD_FB_PTR     = 2;
const SLSP_WORD_MASK_PTR   = 3;
const SLSP_DESC_WORDS      = 4;
```

---

## 2. Surface Creation & Initialization

Surfaces are allocated from a linear arena via [`slsp_create!`](../sagr/sys/slsp.sinc):

```sinc
// Allocate 1080p (1920x1080) Surface with RGBA8 format
surface = slsp_create!(arena, 1920, 1080, 0);

fb_ptr   = surface.SLSP_WORD_FB_PTR;
mask_ptr = surface.SLSP_WORD_MASK_PTR;
```

* **Zero Allocation During Frames**: The framebuffer and dirty mask pointers remain fixed for the lifetime of the surface.

---

## 3. The 512-Word 4K Dirty Tile Bitmask

SAGR eliminates full-frame re-rendering by tracking modified regions at micro-tile granularity.

* **Resolution Scaling**: `1080p` uses $120 \times 68 = 8{,}160\text{ tiles}$ (`row 67` flushes `8` rows); `4K` ($3840 \times 2160$) uses $240 \times 135 = 32{,}400\text{ tiles}$ (up to $240 \times 136 = 32{,}640$ tiles).
* **Bitmask Size**: Exactly **512 64-bit words** ($512 \times 64 = 32{,}768\text{ bits} = 4{,}096\text{ bytes}$, one 4 KB page).
* **Hardware Acceleration**: SAGR scans modified tiles using x86-64 BMI1 hardware instructions:
  - `tzcnt` (`ctz64`): Finds the next active dirty tile index in 1 cycle.
  - `blsr` (`blsr64`): Clears the lowest set bit in 1 cycle.

### Scanning Dirty Tiles ([sagr/pure/bitops.sinc](../sagr/pure/bitops.sinc)):
```sinc
loop (w_idx:SLSP_DIRTY_WORDS = 0 .. SLSP_DIRTY_WORDS) [
    w_val = mask_ptr@[w_idx];
    if (w_val != 0) [
        loop (step:64 = 0 .. 64) [
            if (w_val != 0) [
                b_idx = ctz64(w_val);
                tile_idx = (w_idx << 6) + b_idx;
                ty = tile_idx / tw_cnt;
                tx = tile_idx - (ty * tw_cnt);
                row_cnt = lm_min(TILE_DIM, surf_h - (ty << 4));

                // Weave, shade, and flush only this modified tile:
                dest_base = fb_ptr + ((ty << 4) * stride) + (tx << 6);
                lm_weave_tile_backdrop!(tape, total_cords, tx, ty, 0, 0, 0, warp_scratch, cov_scratch);
                lm_shade_tile_rgba!(cov_scratch, fg, bg, tile_words);
                slsp_beam_flush_tile!(dest_base, stride, row_cnt, tile_words~);

                w_val = blsr64(w_val); // Clear processed bit
            ]
        ]
    ]
]
```

---

## 4. The Beam Flush (`slsp_beam_flush_tile!`)

Once a $16 \times 16$ tile is rasterized in L1 scratch memory, [`slsp_beam_flush_tile!`](../sagr/sys/slsp.sinc) streams up to `rows` scanlines (`1..16`, `128` 64-bit words for a full tile) directly into the destination pointer (`dest_base = fb_ptr + (y_top * stride) + (tx << 6)`):


```sinc
fn slsp_beam_flush_tile!(dest_base, stride, rows, tile_words~) [
    loop (row:TILE_DIM = 0 .. rows) [
        loop (col:TILE_SCANLINE_WORDS = 0 .. TILE_SCANLINE_WORDS) [
            val = tile_words@[col];
            dest_base@[col] = val; // 64-bit word write
        ]
        dest_base = dest_base + stride;
        tile_words = tile_words + 64;
    ]
    ret 0;
]
```

* **Linearity Contract (`~`)**: The `tile_words~` parameter enforces the SINC linearity contract, guaranteeing zero memory aliasing and allowing the compiler to emit streaming stores without stack reloads.
