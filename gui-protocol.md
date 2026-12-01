# GUI Protocol & Framebuffer Transport

## Processes

```
xg223_emu.py --gui ──spawn──> python3 emu/lcd_window.py --scale=N --shm=<name> --pipe-input
```

- Emulator owns the shared-memory segment and unlinks it on exit.
- `lcd_window.py` polls the framebuffer at ~60 FPS (`POLL_MS = 16`) and streams
  input events back over its stdout pipe (or `emu/input_events.jsonl` when run
  standalone without `--pipe-input`).

## Shared memory layout

Created via `multiprocessing.shared_memory`, size `16 + FB_BYTES`
(`FB_BYTES = 240*400*4 = 384000`).

| Offset | Size | Type | Field |
|---|---|---|---|
| `0` | 8 | `Q` | `frame_seq` — incremented on every published frame |
| `8` | 4 | `I` | `speed_x100` — emulation speed ×100 (e.g. `100` = 1.00×) |
| `12` | 4 | `I` | `fps_x10` — GUI FPS ×10 |
| `16` | 384000 | bytes | Framebuffer, 240×400×4 **BGRX** (XRGB8888 little-endian = bytes `[B,G,R,X]` per pixel, row pitch 960 B) |

Header packed as `struct.Struct("<QII")`.

The window treats `seq` as a dirty flag: it only re-uploads the image when
`seq` changes (or on the first frame).

## `publish_fb(fb_ptr)`

Called by `hook_frame_present` (`0x405B3EAC`) and once on snapshot load.

1. Validates `0x80000000 <= fb_ptr < 0x83FA0000`.
2. Copies `FB_BYTES` from `dram_np[fb_ptr - DRAM_BASE]` into `fb_shm_np`
   (the shared-memory view) — zero-copy NumPy slice assignment.
3. Increments `frame_seq`, updates header speed/FPS.

Fallback when not in GUI mode: writes `emu/fb_live.raw.tmp` then
`os.replace` → `emu/fb_live.raw` (atomic-ish, used by standalone
`lcd_window.py` and debugging).

`dump_live_fb()` (unused legacy path) also writes `emu/fb_live0.raw` /
`fb_live1.raw` from the two ACME buffers every 4th dump.

## Telemetry

Every 0.5 s of wall time in GUI mode:

```
speed_x100 = round(perf_window_ticks * TICK_DT / pdt * 100)   # clamped 999
fps_x10    = round(perf_window_frames / pdt * 10)             # clamped 9999
```

- `perf_window_ticks` counts IRQ ticks (each = `TICK_DT ≈ 4.8828 ms` of guest
  time), so `speed` measures guest-time vs wall-time.
- `perf_window_frames` counts `publish_fb` calls.
- Both are packed into the shm header for the window's status bar.

## GUI event loop behavior

In GUI mode the main loop **paces idle ticks to wall-clock realtime**:

- `next_tick_time += TICK_DT` per tick; if the next tick is >0.4 ms away the
  emulator sleeps (`select` on the input pipe when idle, so input wakes it
  immediately; `time.sleep` otherwise).
- If it falls >50 ms behind, the schedule is re-anchored.
- Input events still require `irq_ticks - last_input_tick >= 2`.

## `lcd_window.py` CLI

```
python3 emu/lcd_window.py [--scale N] [--shm NAME] [--pipe-input]
```

- `--shm`: attach to emulator's segment; falls back to polling
  `emu/fb_live.raw` by mtime when absent or on error.
- `--pipe-input`: emit events as JSONL on stdout (emulator reads the fd).
  Otherwise append to `emu/input_events.jsonl`.
- Unregisters itself from `multiprocessing.resource_tracker` so closing the
  window doesn't unlink the emulator-owned segment.

## Key handling details

- `frame_from_bgrx()` uses Pillow `Image.frombuffer("RGB", (240,400), buf,
  "raw", "BGRX", 0, 1)` — pure C conversion, then `ImageTk.PhotoImage`.
- Scale uses `Image.NEAREST` (integer `scale`, canvas `cw×ch`).
- Visual overlays (focus cursor, tap ripple) are Tk canvas items tagged
  `"overlay"`, redrawn only when their state key changes.
