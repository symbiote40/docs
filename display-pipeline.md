# Display Pipeline

## Constants

| Constant | Value |
|---|---|
| `FB_W` / `FB_H` | 240 × 400 |
| `FB_BPP` | 4 (32 bpp XRGB8888/BGRA) |
| `FB_BYTES` | 384,000 (`FB_W*FB_H*4`) |
| Row pitch | 960 B (`0x3C0`) |
| Pixel format | LE bytes `[B, G, R, X]`; `fb32_to_image()` converts via `arr[:,:, [2,1,0]]` → RGB PNG |

## Framebuffers & display struct

- **ACME double buffers**: `0x800F5200` and `0x80152E00` (DRAM). These are the
  two surfaces ACME_UPDATE_TASK alternates between.
- **Display struct**: `0x801B175C`. Two buffer descriptors at offsets
  `+0x24` and `+0x38` (stride `0x14` = 5 words). Descriptor word 0 = fb
  pointer; other words = geometry/format (dumped as `[FB_SWAP]`/`[FB_FINAL]`).

```python
fb0, bid0 = unpack("<2I", mem[0x801B175C + 0x24 : +8])
fb1, bid1 = unpack("<2I", mem[0x801B175C + 0x38 : +8])
# bid0/bid1 = buffer IDs used by G2D dst_id
```

- **Display state struct**: `0x81AB6628` (event flags at `+0x2C`; bytes
  `0x81AB662A/0x81AB662B` = "transfer in progress" flags for IRQ99).

## Frame-present path

`hook_frame_present` @ `0x405B3EAC` (`bl 0x40572afc` inside ACME_UPDATE_TASK):

- `R4` = update message; `[R4+4]` → surface descriptor; `[surf_desc+0]` →
  `fb_ptr`.
- `publish_fb(fb_ptr)` copies the frame into GUI shm (see
  [gui-protocol.md](gui-protocol.md)).

## G2D compositor emulation — `hook_g2d_composite` @ `0x405B46EE`

Fires at the `bl 0x405B74EE` call site in ACME's update task. Reimplements
the X-GOLD 2D blitter in NumPy because the hardware isn't modeled.

### Arguments / context

| Source | Meaning |
|---|---|
| `R0` = `dst_id` | Buffer ID — matched against `bid0`/`bid1` from disp struct to pick `dst_fb`/`other_fb` |
| `R2` = `clip_ptr` | Pointer to clip rect `{cx, cy, cw, ch}` (u32 ×4); falls back to full screen |
| `[SP+4]` | `layer` — head of layer linked list |

### Layer list walk

- Up to 32 layers; each record is 96 bytes (`24 × u32`); next pointer at
  `w[0x5C//4]` = `w[23]`.
- `surf_wrap` = u32 at `cur - 0x20` — surface wrapper pointer or `0`.
- Source rect `sx,sy,sw,sh` = `w[5..8] >> 16`; dest rect `dx,dy,dw,dh` =
  `w[9..12] >> 16` (16.16 fixed point).
- Intersection with clip rect computed in integer pixels.

### Surface wrapper (`surf_wrap != 0`)

Header = 7 u32 at `surf_wrap`:

| Word | Fields |
|---|---|
| `sw_hdr[0]` | `src_ptr` (DRAM pixel data); if 0, dereference `sw_hdr[6]` once |
| `sw_hdr[1]` | `w` (low 16) \| `h` (high 16) |
| `sw_hdr[2]` | `pitch` (low 16, bytes/row) \| `fmt` (high 16) |
| `sw_hdr[3..6]` | other surface metadata (`sw_hdr[6]` = indirect src ptr) |

Formats observed:

- `fmt == 0x0D` **or** `pitch == w*2` → RGB565 source: expands 5-6-5 to
  8-bit channels (`*255//31`, `*255//63`), writes opaque pixels.
- `pitch == w*4` → 32-bit source: if `fmt == 0x0C` or any alpha ≠ `0xFF`,
  and flag `w[4] & 0x2000` is clear → **alpha blend**
  `out = (src*a + dst*(255-a)) // 255` per channel, alpha forced `0xFF`;
  otherwise copy `src32 | 0xFF000000`.

### Solid fill / buffer copy (`surf_wrap == 0`)

- If `w[4] & 0x01000000` (preserve flag) and `other_fb` valid → copy the
  same rect from the **other** double-buffer (unchanged-region preserve).
- Else fill with solid color `w[1] | 0xFF000000` (ARGB8888).

### Why it's needed

`0x405B3D98`'s semaphore wait is NOP'd because this hook performs the blit
synchronously — no hardware completion ISR will ever arrive.

## DCC / MIPI-DBI panel

The TPO 240×400 RGB565 panel is emulated entirely through MMIO reads (see
[mmio-registers.md](mmio-registers.md#dcc--mipi-dbi-display--e100xxxx)):

- Commands written to `0xE1008000`; `value & 0xFF` becomes `dcc_rx_cmd`.
- Parameter/data reads from `0xE100C000` return canned responses
  (`dcc_panel_ids` for `0xDA–0xDC` RDID, `dcc_panel_reads` for DCS get
  commands).
- `0xE10000C0` bit 9 and `0xE10000B4` bit 4 are hard-coded "done" status.

## DMA-done patch

`0x4082ED68` is patched to `nop; bl 0x4082ec3c` so the DCC transfer-done
handler runs synchronously at frame-DMA start; `0x405862AE` NOPs the
VSync/DMA-done semaphore wait in `disp_swap_buffers`.

## Verbose-only FB instrumentation

- `hook_fb_swap` @ `0x405A59AC` — dumps `prev`/`cur` FB PNGs per swap.
- `hook_fb_write` / `hook_surf_write` — first-20 write traces into the FB
  and surface regions.
- `hook_disp_dbg` / `hook_disp_state_wr` — display event/state tracing.
- End-of-run dumps: `emu/fb_final_{0,1}.png`, `emu/fb_live{0,1}.raw`,
  `emu/cand_*.png` (DRAM scan for stray RGB565 frames), `emu/hivec_tail.bin`.
