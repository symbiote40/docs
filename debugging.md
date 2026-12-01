# Debugging & Environment Variables

## Environment variables

| Variable | Effect |
|---|---|
| `EMU_VERBOSE` | Same as `--verbose`: XTI trace, KLOG, MMIO event log, `[OS_TASK_START]`, `[TX_CREATE]`, `[FB_SWAP]`/`[FB_WR]`/`[SURF_WR]`/`[DISP_*]` traces, `[MSGSEND]`/`[RECV]`, poll detection, DCC command traces. |
| `EMU_SCKT_TRACE` | `hook_sckt_msg` @ `0x406E94A0` — prints every SRVSCKT_TASK message (type, ptr, first 48 bytes, ≤3 per type). |
| `EMU_DCC_TRACE` | Verbose-only: logs **every** DCC MMIO write (otherwise only first 10, cmds 263–310, and writes of DRAM pointers). |
| `EMU_EXTRA_CALLS` | Comma-separated `func:r0:r1[:r2]` hex specs appended to the next IRQ99 call chain. |
| `EMU_CHAIN_TRACE` | Prints PC/LR/SP/CPSR at call-stub + DCC-ISR-chain addresses (`0xFFFF1E00`, `+0x28`, `0x4176E200/0x4176E22C/0x4176E2F4/0x4176E328`). |

## IRQ / timer model

The emulator doesn't run a real interrupt controller — it injects ARM IRQ
exceptions at the RTOS idle point:

- **STM counter**: 20.48 MHz (`STM_HZ`), `TICK_DT ≈ 4.8828 ms` per tick
  (204.8 ticks/s ≈ 1.00× realtime). `sync_stm_realtime()` lazily advances it
  from wall-clock `perf_counter` deltas (clamped to 50 ms).
- **Tick alternation**: even ticks → IRQ 3 (STM 5 ms OS tick); odd ticks →
  IRQ 51 (CapCom0 `cc02` 4096 Hz LP timer) once booted and its ISR is
  registered at `0x80091D40 + 51*8`.
- **IRQ 51 setup**: guest's `0xFFFEDE58` timestamp primed with
  `(stm // 5000) & 0xFFFF`; `mmio_regs[0xE4000088] |= 0x04` (CapCom0 MIS bit2).
- **STM advance per tick**: `stm_counter = max(stm + 100000, cmp0 + 16)`
  where `cmp0 = mmio_regs[0xE4500040]`.
- **Injection**: `CPSR = (old & ~0x3F) | 0x92` (IRQ mode `0x12`, I-bit set,
  ARM state), `SPSR = old CPSR`, `LR = old_pc + 4`, `PC = 0xFFFF0018`.
  `pending_irq` is visible via MMIO `0xE0000484`/`0xE0000488`; ACKed by
  writing bit0 to `0xE0000480`.
- **WFI path**: `wfi` @ `0xFFFF1DAC` → PC forced to `0xFFFF1DF8` (`bx lr`),
  `wfi_wake` armed; the IRQ window check @ `0x419AFB90` fires the injection
  at the next IRQ-enabled point.

## Poll detection

In verbose mode, `(addr, PC)` MMIO read pairs are counted; at 100,000 reads
`[POLL_DETECT]` prints and `emu_stop()` fires — catches firmware stuck
loops on unimplemented hardware.

## Input timing rules

- Injection only at idle (`hook_idle`/`hook_wfi_irq_window` →
  `fire_irq_flag` → `emu_stop` → main loop).
- ≥ 2 IRQ ticks between inputs (~9.8 ms, 100 Hz cap).
- Move events coalesced; `stm_counter` bumped ≥ 5000 (1 RTC tick) between
  samples for monotonic timestamps.

## Performance notes

- **Never** pass `count` or `timeout` to `emu_start` in fast mode —
  documented 10–78× TCG slowdown.
- `use_fast_mode` = GUI mode OR no positional `max_insns` OR
  `max_insns >= 10_000_000`.
- `irq_chunk` (non-fast only): 10M insns, 1M verbose.
- GUI pacing: idle ticks wall-clock paced via `next_tick_time += TICK_DT`;
  `select()` on the input pipe wakes instantly on events.
- `hook_sched` self-deletes after first hit when loading a snapshot
  non-verbose (saves per-context-switch overhead).
- XTI trace window mapped as plain RAM unless verbose.

## Common log prefixes

| Prefix | Source |
|---|---|
| `[KLOG #]` | `hook_klog` @ `0x407624DC` |
| `[XTI]` | trace-window writes |
| `[DCC_CMD]`/`[DCC]`/`[DCC_DATA]`/`[DCC_R]` | DCC MMIO |
| `[NEW_MMIO]`/`[MMIO]` | first-touch MMIO page / verbose events |
| `[POLL_DETECT]` | 100k-read stuck poll |
| `[OS_TASK_START]`/`[TX_CREATE]`/`[MTC_DBG]` | thread lifecycle (verbose) |
| `[MTC_SYNC_ENTER]`/`[MTC_SYNC_RESP]`/`[MTC_WAIT1_*]` | MTC boot sync |
| `[ASSERT_SKIP]` | neutralized `os_assert_fail` (verbose) |
| `[FLASH_WRITE]`/`[ERASED_MEMCPY]` | flash write emulation |
| `[INPUT]` | injected touch/key |
| `[CALL_MAGIC]`/`[CHAIN]`/`[CHAIN_BUILD]`/`[EMU_START]` | call-chain machinery |
| `[IRQ #]`/`[IRQSEL #]`/`[IDLE]` | IRQ injection pacing |
| `[FB_SWAP]`/`[FB_WR]`/`[SURF_WR]`/`[DISP_DBG]`/`[DISP_WR]`/`[ACME_CB]`/`[COMP]`/`[UI_POLL]` | display pipeline (verbose) |
| `[SCKT_MSG]` | `EMU_SCKT_TRACE` |
| `[SNAP]` | snapshot save/load |
| `[GUI]` | LCD window lifecycle |
| `[FAULT]`/`[INTR]` | memory faults / CPU exceptions |
| `[SCAN]`/`[FB_FINAL]`/`[Task Table]`/`[ICU]` | end-of-run diagnostics |

## End-of-run diagnostics (non-GUI)

After `emu_start` returns:

1. All `[FAULT]` lines.
2. Final `PC/SP/LR/CPSR` + `R0–R12` dump + `disasm_at(PC-8)` + high-vector
   region disasm (`0xFFFF1900`, 48 insns) → `emu/hivec_tail.bin`.
3. `[FB_FINAL]` — both double-buffered FBs → `fb_final_{0,1}.png` +
   `fb_live{0,1}.raw`.
4. Nokia OS task table dump (see [firmware-structures.md](firmware-structures.md)).
5. Blocked-thread stack code-pointer scan for known TCBs
   (`0x81B2A738`, `0x81A84B20`, `0x83F37100`, `0x81A1EB20`).
6. Enabled ICU IRQ registers + full nonzero ISR table.
7. Last 30 `mmio_events`.
8. Display struct dump + `fb32_to_image` → `final_fb_{24,38}.png`.
9. DRAM scan for stray 240×400 RGB565 frames → `cand_*.png`.
