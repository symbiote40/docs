# Flash Image & PFOW Overlay

## `flash_40000000.bin`

- ~106 MB NOR flash dump, base `0x40000000`.
- Produced by `emu/extract_flash.py` from FIASCO update packages in
  `Firmware/`:
  - `rm843__08.22.mcusw`
  - `rm843__08.22.ppm_i`
  - `rm843__08.22.image_i_059N952`
- FIASCO record tags parsed: `0x54` (14-byte hdr: len@+10, addr@+14,
  payload@+19) and `0x5d` (50-byte hdr: len@+41, addr@+45, payload@+50,
  `0xFF`-padded to next record).
- Unwritten flash = `0xFF`; emulator fills the mapped tail
  (`len(image)` → `0x47FE0000`) with `0xFF` too.
- Only `0x07FE0000` bytes mapped — the top 128 KB is the PFOW MMIO overlay
  (below).

## PFOW (Numonyx/Micron PCM) overlay controller

Memory-mapped at `0x47FE0000`, size `0x20000`, implemented with
`mu.mmio_map` + Python callbacks over `pfow_mem` (a `bytearray`).

### Register map (offsets from `0x47FE0000`)

| Offset | Access | Meaning |
|---|---|---|
| `0x00–0x13` | R/W | ID header — initialized to `"PFOW"` magic: `50 46 4F 57 00…00 40 40` (10 × u16). Writes ignored. |
| `0x80` | R/W | Command register (u16). |
| `0x88` | R/W | Address register (u32) — flash-relative offset. |
| `0xC0` | R/W | Control register (u16). Bit 0 = start; cleared after command. |
| `0xCC` | R | Status register (u16): bit 15 (`0x0080`) = READY, bit 0 = BUSY. First read after a command returns `0x0000` once (`pfow_busy` countdown) then `0x0080`. |
| other | R/W | Backing store `pfow_mem` (1/2/4-byte accesses). |

### Emulated command

- `cmd == 0x20` → **Block Erase (128 KB)**: when `0xC0` bit0 written,
  `blk_addr = (0x40000000 + rel_addr) & ~0x1FFFF`; if inside
  `0x406600000–0x47FDFFFF` (flash offset `0x06600000`–`0x07FDFFFF`), that
  128 KB is filled with `0xFF` in guest memory. `pfow_busy` set → next
  `0xCC` read returns BUSY once, then READY.
- `0xC0` is cleared to 0 after handling.

This lets the firmware's flash filesystem/GC see erased blocks without real
wear-leveling.

## Flash-write hook

`hook_flash_write` @ `0x40571F6A` intercepts the firmware's
`flash_write(dst, src, len)` and performs `uc.mem_write(dst, src_bytes)`
for `0x40000000 <= dst < 0x47FE0000`, returns `R0=0`, `PC=LR`. Counts logged
as `[FLASH_WRITE #n]` in verbose (first 10).

## Erased-region guard

`hook_erased_memcpy` @ `0x40572490` prevents `memcpy` from reading huge
erased regions (`0x47E00000–0x48000000`, len > 0x1000) or absurd lengths —
returns length 0 instead.

## ADL flash guard

`hook_adl_flash` @ `0x4057220A` forces `R4 = 0x47F00000` when it would point
outside flash or be unaligned — keeps ADL filesystem code on the PFOW-backed
region.
