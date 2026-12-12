# Chapter 5: The Jacquard Loom Rasterizer (Warp & Weft)

The **Jacquard Silicon Loom** ([`sagr/pure/loom.sinc`](../sagr/pure/loom.sinc)) is the rasterization core of SAGR.

Traditional software renderers sort edge intersections per scanline ($O(E \log E)$).

SAGR uses commutative area accumulation:

Because addition is commutative ($A + B = B + A$), edge cords can pluck the vertical grid lines in **any arbitrary order**. The rasterizer integrates 2D coverage using a 4-cycle branchless parallel prefix sum.

---

## 1. Stroke 1: The Warp Pluck Gate (`lm_pluck_cord!`)

A $16 \times 16$ micro-tile contains 16 horizontal pixel rows. When an edge cord intersects a tile, [`lm_pluck_cord!`](../sagr/pure/loom.sinc) slices the cord into individual row intersections.

```
       Column 0    Column 1    Column 2           Column 15
Row 0: ──┬───────────┬───────────┬───────── ... ────┬────────► Warp Thread 0
Row 1: ──┼───────────┼───────────┼───────── ... ────┼────────► Warp Thread 1
Row 2: ──┼───────╲───┼───────────┼───────── ... ────┼────────► Warp Thread 2
                 ▲
          Edge Cord Pluck (Adds Signed Area Delta: ΔA0, ΔA1)
```

For each row, the line segment between $(x_a, y_a)$ and $(x_b, y_b)$ forms a trapezoid:
* $\Delta y = y_b - y_a$ (Height of slice)
* Sub-pixel horizontal displacement contributes signed area flux into the columns.
* Area deltas are deposited directly into `warp_scratch[row * 16 + col]`.

---

## 2. Stroke 2: The Weft Shuttle (`lm_weft_row!`)

Once all cords have plucked the warp threads, the **Weft Shuttle** integrates the area fluxes horizontally across each row using a **sequential running accumulator**:

```sinc
fn lm_weft_row!(warp_scratch, row) [
    base = row * 16;
    acc = 0;
    loop (c:TILE_DIM = 0 .. TILE_DIM) [
        idx = base + c;
        val = warp_scratch@[idx];
        acc = acc + val;
        warp_scratch@[idx] = acc;
    ]
    ret 0;
]
```

* **Speed**: Executes `16` sequential additions and **`32` L1 memory ops per row** (`16` loads + `16` stores vs. `147` L1 memory ops in the old 4-pass Hillis-Steele loop — **`~4.6×` fewer L1 operations**) with 100% linear forward L1 access.
* **Zero Sorting**: The weft shuttle fills polygon interiors and produces anti-aliased edge values simultaneously.

---

## 3. Stroke 3: Branchless Winding Rule Resolution

Once the raw prefix sum is computed, each pixel holds a cumulative winding value $W$. SAGR resolves coverage $\alpha \in [0..256]$ branchlessly:

### A. Non-Zero Winding Rule (`lm_resolve_nonzero`)
$$\alpha = \min(|W|, 256)$$
```sinc
fn lm_resolve_nonzero(w) [
    aw = bo_abs(w);
    res = lm_min(aw, 256);
    ret res;
]
```

### B. Even-Odd Winding Rule (`lm_resolve_evenodd`)
Uses binary folding around $512$:
```sinc
fn lm_resolve_evenodd(w) [
    aw = bo_abs(w);
    m = aw & 511;
    fold = 512 - m;
    res = lm_min(m, fold);
    ret res;
]
```

---

## 4. Multi-Tile Horizontal Backdrop Tension

When a polygon spans across multiple horizontal tiles ($Tx = 0, 1, 2...$):
* **Tile 0 (Enter)**: Contains the left downward edge. At column 15, the exit tension is $256$.
* **Tile 1 (Solid Interior)**: Contains no edges. It inherits `in_backdrop = 256` from Tile 0. The tile is recognized as a **Solid Interior** and filled at 100% coverage instantly.
* **Tile 2 (Exit)**: Inherits `in_backdrop = 256`. The right upward edge cancels the tension down to $0$, producing `out_backdrop = 0`.

The 272-word `warp_scratch` buffer is partitioned into two regions: words `0..255` hold the $16 \times 16$ pixel columns, while words `256..271` store the 16 right-edge carry-out values (`256 + row`) for rows $0..15$. When a cord crosses or spills past the column 15 boundary, its flux accumulates directly into this 17th carry slot to seed the backdrop tension of the next tile.

This tension carry guarantees that shapes spanning across the screen never glitch or break at 16-pixel tile boundaries.
