# Command Line & Snapshots

## `xg223_emu.py` CLI

```
python3 emu/xg223_emu.py [options] [max_insns] [max_ticks]
```

### Options

| Option | Effect |
|---|---|
| `--gui` | Launch `emu/lcd_window.py` Tkinter window; run until window closed. Implies unlimited `max_insns`/`max_ticks`. |
| `--scale N` | GUI window scale factor 1–4 (default 1). |
| `--save-snap FILE` | Pickle snapshot saved once the OS reaches idle (`irq_ticks >= 255`, or `>= 10` when resuming from a snapshot). |
| `--load-snap FILE` | Restore RAM/CPU/MMIO state from a snapshot before starting emulation. |
| `--verbose` | `EMU_VERBOSE=1` equivalent: XTI/KLOG/MMIO traces, task/thread creation logs, frame dumps, poll detection. |
| `[max_insns]` | First positional arg: instruction budget (default 60,000,000). |
| `[max_ticks]` | Second positional arg: IRQ tick budget (default 20). |

### Environment variables

See [debugging.md](debugging.md) for the full list (`EMU_VERBOSE`,
`EMU_SCKT_TRACE`, `EMU_DCC_TRACE`, `EMU_EXTRA_CALLS`, `EMU_CHAIN_TRACE`).

### Execution engine notes

- Fast mode (`use_fast_mode`) is enabled in GUI mode, when no positional
  `max_insns` is given, or when `max_insns >= 10_000_000`. It calls
  `emu_start(start, 0)` with **no count and no timeout** — passing either
  disables Unicorn TCG translation-block chaining and causes a 10–78×
  slowdown (documented in the source comments).
- `irq_chunk` is 10,000,000 instructions (1,000,000 in verbose mode) — only
  used in non-fast mode.
- The emulation loop is driven by `emu_stop()` from `hook_idle`
  (`0xFFFF1980`) and `hook_wfi_irq_window` (`0x419AFB90`): every time the
  RTOS reaches idle with IRQs enabled (`CPSR.I == 0`), one IRQ tick is
  injected (see [debugging.md](debugging.md) → "IRQ model").

## Snapshot format

Snapshots are Python `pickle` files (protocol 4) written by `save_snapshot()`.

```python
data = {
    "regs":   {UC_ARM_REG_*: value, ...},   # R0–R12, SP, LR, PC, CPSR, SPSR
    "mem":    [(base, bytes), ...],          # full dumps of SNAP_MEM regions
    "mmio":   {addr: value, ...},            # entire mmio_regs dict
    "stm":    stm_counter[0],                # 20.48 MHz free-running counter
    "pending": pending_irq[0],               # IRQ number or None
    "irq_ticks": irq_ticks[0],
    "dcc_writes": dcc_writes[0],
    "seen_tasks": bool,                      # whether ThreadX threads were seen
}
```

### Regions serialized (`SNAP_MEM`)

| Base | Size |
|---|---|
| `0x00000000` (SRAM) | 2 MB |
| `0x00400000` (Boot ROM) | 1 MB |
| `0x80000000` (DRAM) | 64 MB |
| `0xFFF00000` (HIVEC/TCM) | 1 MB |

Flash (`0x40000000`), MMIO space, PFOW, DSP RAM and the XTI window are **not**
serialized — flash is reloaded from `emu/flash_40000000.bin`, MMIO state is
restored from the `mmio` dict, and code patches are re-applied every run.

### Snapshot files in `emu/`

| File | Contents |
|---|---|
| `boot.snap` / `boot2.snap` | Early boot states (NOKIA logo / pre-UI). `boot2` resumes into the live UI in ~40 s. |
| `home.snap` | Fully booted home screen — fastest path to UI (~1 s). |
| `idle.snap` | Idle snapshot. |

~71 MB each (mostly the 64 MB DRAM dump).

### Load-time fixups (`load_snapshot`)

- `mmio_regs` restored wholesale, then forced:
  `0xE10000C0 = 0x200`, `0xE49030B4 = 0x00111001`, `0xE49030E4 = 0x10`.
- `icu_470[0]` resynced from `mmio_regs[0xE0000470]`.
- `rtc_last[0]` recomputed as `(stm // 5000) & 0xFFFF`; the guest's 4096 Hz
  timestamp at `0xFFFEDE58` is overwritten with it.
- `irq_ticks[0]` reset to **0** so `--load-snap` runs get a fresh IRQ budget.
- `seen_tasks` seeded with a dummy entry if the snapshot had tasks.
- `sanitize_jit_str_pc(0xA0400000, 0xA0410000)` re-run over the JIT region.
- In `--gui` mode, the active framebuffer (from display struct `0x801B175C`)
  is published to shared memory immediately so frame 0 is correct.
