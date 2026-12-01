# Memory Map

All addresses are guest physical addresses. The emulator maps these regions in
`xg223_emu.py` before writing the boot state.

## Regions

| Region | Base | Size | Backing | Notes |
|---|---|---|---|---|
| SRAM | `0x00000000` | 2 MB (`0x00200000`) | Unicorn RAM | Low vectors, boot TLV, scratch |
| Boot ROM | `0x00400000` | 1 MB (`0x00100000`) | Unicorn RAM (emulated) | Version signature + stubs spoofed |
| NOR flash | `0x40000000` | `0x07FE0000` (~128 MB) | `emu/flash_40000000.bin` | Top 128 KB excluded (PFOW overlay) |
| DRAM (cached) | `0x80000000` | 64 MB (`0x04000000`) | `ctypes` buffer via `mem_map_ptr` | Main OS heap, framebuffers |
| DRAM (uncached) | `0xA0000000` | 64 MB | **same buffer** as `0x80000000` | Uncached alias; JIT emits code here |
| High Vectors / TCM | `0xFFF00000` | 1 MB (`0x00100000`) | Unicorn RAM | Exception vectors at `0xFFFF0000+`, call stubs at `0xFFFF1E00` |
| MMIO | `0xE0000000` | 256 MB (`0x10000000`) | `mmio_read`/`mmio_write` | See [mmio-registers.md](mmio-registers.md) |
| DSP / shared RAM | `0x18000000` | 4 MB (`0x00400000`) | Unicorn RAM | Modem/DSP shared region |
| XTI trace/UART | `0x18400000` | 8 MB (`0x00C00000`) | MMIO only in `--verbose`; plain RAM otherwise | Per-subsystem trace channels |
| PFOW overlay | `0x47FE0000` | 128 KB (`0x00020000`) | `pfow_mem` bytearray + MMIO | See [flash-pfow.md](flash-pfow.md) |

## DRAM aliasing

`dram_buf` is a single `ctypes.c_uint8 * 64MB` allocation mapped twice with
`uc.mem_map_ptr` at `0x80000000` and `0xA0000000`. Consequences:

- Reading/writing `0xA0xxxxxx` is identical to `0x80xxxxxx`.
- `dram_np` (NumPy view over `dram_buf`) is used for fast framebuffer math —
  index with `addr - DRAM_BASE` (works for the `0x80` alias only).
- Nokia's SW-blitter JIT emits ARM code into `0xA0400000+` (the uncached alias
  of `0x80400000`); when it calls the I-cache flush at `0x406B64D2`, the hook
  also invalidates the `0x80` alias range (`r0 - 0x20000000`).

## Flash image details

- `emu/flash_40000000.bin` is ~106 MB (`0x65E00000`-ish span), produced by
  `extract_flash.py` from FIASCO packages in `Firmware/`.
- Only `0x07FE0000` bytes are mapped at `0x40000000`; the remainder of the
  128 MB NOR space is unmapped.
- Bytes past the end of the image up to `0x47FE0000` are filled with `0xFF`
  (erased NOR), **not** zero.
- Range `0x406600000`–`0x47FE0000` (flash offset `0x06600000`+) is the
  writable filesystem/data region emulated by PFOW block erase.

## High vectors / TCM

- Exception vectors live at `0xFFFF0000`–`0xFFFF00FF` style addresses inside
  the mapped `0xFFF00000` region: IRQ vector = `0xFFFF0018`, used by the
  emulator's manual IRQ injection.
- `0xFFFF18DC` — ThreadX context-switch hook point.
- `0xFFFF1980` — RTOS idle loop entry (triggers IRQ injection + emu pacing).
- `0xFFFF1DAC` — ARM1176 `wfi` instruction site; hook redirects PC to
  `0xFFFF1DF8` (`bx lr`) and arms `wfi_wake`.
- `0xFFFF1E00` — `CALL_STUB_BASE`: 0x40-byte ARM stubs for manual function
  calls. `0xFFFF2000` — `CALL_MAGIC` return landing pad. See
  [call-chain-api.md](call-chain-api.md).
- `0xFFFEDE58` — TS_LP_TIMER's last 4096 Hz timestamp (restored on snapshot
  load so IRQ 51 doesn't see a time jump).
- `0xFFFEEC00` — dedicated scratch SP for injected input calls.

## Boot state

Written once before `emu_start`:

```python
mu.mem_write(0x00010000, boot_tlv)   # boot parameter TLV block
mu.reg_write(UC_ARM_REG_R2, 0x00010000)
mu.reg_write(UC_ARM_REG_CPSR, 0xD3)  # SVC mode, IRQs masked, ARM state
pc = 0x40520400                     # firmware entry point
```

`boot_tlv` encodes: memory regions (SRAM `0x08000000/0x20000`?, flash
`0x40000000`), OS version `1`, and a terminator tag `0x02`.
