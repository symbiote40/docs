# Code Hooks

Every `mu.hook_add` in `xg223_emu.py`. `UC_HOOK_CODE` hooks fire before the
instruction at `begin`–`end` executes; `UC_HOOK_MEM_*` hooks fire on memory
access; `UC_HOOK_INTR` catches CPU exceptions.

## Always-on hooks

| Address | Type | Handler | Purpose |
|---|---|---|---|
| `0x407624DC` | CODE | `hook_klog` | KLOG/printf entry — prints format string (`R0`) + `R1–R3` in verbose (first 120 calls). |
| `0x40571EAC` | CODE | `hook_asic_id` | Spoofs PMIC/ASIC ID: writes `0x0E` to `[R4+0x12]` when it reads `0xFF` (entry 0 of ID table `0x41B52C40`). |
| `0x40571F6A` | CODE | `hook_flash_write` | Emulates `flash_write(dst=R0, src=R1, len=R2)` directly into mapped flash; returns `R0=0`, jumps to `LR`. |
| `0x41565A70` / `0x41565A76` | CODE | `hook_rf_selftest` / `_ret` | Semaphore-wait unblock: forces `R1=0` (TX_NO_WAIT) or `R0=0` (TX_SUCCESS) for known stack ranges and `HW_DISPLAY_SEMS` (`0x81A26D60`, `0x81A26E10`, `0x81AB6B48`). |
| `0xFFFF1980` | CODE | `hook_idle` | RTOS idle loop — arms IRQ injection (`fire_irq_flag`) or stops at `max_ticks`. |
| `0xFFFF1DAC` | CODE | `hook_wfi` | ARM1176 `wfi` — redirects PC to `0xFFFF1DF8` (`bx lr`), sets `wfi_wake`. |
| `0x419AFB90` | CODE | `hook_wfi_irq_window` | IRQ-enabled point inside sleep thread — performs the deferred IRQ injection after `wfi`. |
| `0xFFFF1E00`… | CODE | `hook_call_magic` @ `0xFFFF2000` | Manual call-chain return landing pad — see [call-chain-api.md](call-chain-api.md). |
| `0x406B64D2` | CODE | `hook_icache_flush` | I-cache invalidate `(start=R0, end=R1)`: sanitizes JIT `str [pc,#imm]!` writes then `ctl_remove_cache`; also invalidates the `0x80` alias of `0xA0` JIT range. |
| `0x4054F924` / `0x4054F964` | CODE | `hook_mtc_wait` | MTC startup sync: pokes "slot ready" bytes into sync structs (`0x41BAA99C`/`0x41BAABF8`/`0x41BAAC54`/`0x41BAAED4`/`0x41BAAF14`), zeroes remaining count `R7` to skip blocking `os_msg_recv`. `0x4054F964` hook only in verbose. |
| `0x4054F28A` / `0x4054F2D2` | CODE | `hook_mtc_wait1` | Second MTC wait stage: same idea, writes `0x01` ready bytes for structs `0x41BAABF8`/`0x41BAAC54`/`0x41BAAED4`. Second address verbose-only. |
| `0x4057220A` | CODE | `hook_adl_flash` | ADL flash helper: if `R4` is outside flash or odd, forces `R4 = 0x47F00000`. |
| `0x40572490` | CODE | `hook_erased_memcpy` | Aborts absurd `memcpy` from erased flash: if `R5(len) > 0x100000`, `R6(dst) < 0x80000000`, or copying >0x1000 from `0x47E00000–0x48000000`, sets `R5 = 0` (len=0). |
| `0x410EADC0` / `0x410EACC0` | CODE | `hook_guard_410ea` | Table-pointer guard: `R7` (resp. `R0`) forced to `0x0000F000` unless it points into DRAM `0x80000000–0x83FFF000` or flash. |
| `0x4092269A` | CODE | `hook_touch_tid` | `os_current_task_id()` spoof → returns `25` (AT_APPL_SRV_TASK) **only** when a call-chain injection is in flight (`call_state[0][3] is None`) and `SP >= 0xFFFE0000` (idle stack). |
| `0x405B46EE` | CODE | `hook_g2d_composite` | G2D 2D-compositor emulation — see [display-pipeline.md](display-pipeline.md). |
| `0x405B3EAC` | CODE | `hook_frame_present` | Frame-present hook — publishes finished framebuffer via `publish_fb()` — see [display-pipeline.md](display-pipeline.md). |

## Conditional hooks

| Address | Condition | Handler | Purpose |
|---|---|---|---|
| `0x406E94A0` | `EMU_SCKT_TRACE` env | `hook_sckt_msg` | SRVSCKT_TASK msg loop: prints `type=R0`, `ptr=R1`, SP, first 48 bytes of msg (dedup ≤3 per type). |
| `0x406B0F2E` | `--verbose` | `hook_mtc` | `[OS_TASK_START]` — resolves thread name via table `0x41BA89B4 + tid*4`. |
| `0x406B0FAC/0x406B0FDE/0x406B102C/0x406B1074/0x406B10BC` | `--verbose` | `hook_mtc_dbg` | MTC debug register dumps. |
| `0x4056A4EC` | `--verbose` | `hook_fatal` | `[ASSERT_SKIP]` — logs skipped assert file/line (`R3`=file, `R2`=line). |
| `0x406D5794` | `--verbose` | `hook_tx_create` | `[TX_CREATE]` — ThreadX thread create: `R0`=TCB, `R1`=name ptr, `R2`=entry fn; logs display/input-related names. |
| `0x4176E2EC/0x41770710/0x417706C8/0x405A59AC/0x4176E368/0x4176E39C` | `--verbose` | `hook_disp_dbg` | `[DISP_DBG]` display event-flag/state dumps around `0x81AB6628`. |
| `0x407EE162` | `--verbose` | `hook_ui_poll` | `[UI_POLL]` UI_TASK queue poll (`R0`=obj, `[R0+8]`=queue). |
| `0x405B4624` | `--verbose` | `hook_acme_cb` | `[ACME_CB]` ACME callback entry regs. |
| `0x405A59BC/0x405A51CC/0x405A59F6/0x409352B0/0x405C63C8/0x405A5896/0x405A5836` | `--verbose` | `hook_comp` | `[COMP]` composite/blitter helper entries. |
| `0x405860F8/0x40572E64/0x4059BA26/0x40573048/0x405B3E08/0x4125D912/0x4125D97E/0x40572E6C` | `--verbose` | `hook_msgsend` | `[MSGSEND]` OS message-send call sites. |
| `0x40922702` | `--verbose` | `hook_recv` | `[RECV]` `os_msg_recv` — first arg `R0`=msg buffer. |
| `0xFFFF18DC` | `not snap_load or verbose` | `hook_sched` | ThreadX scheduler — counts distinct TCBs (`R0`); self-deletes after first hit in non-verbose snapshot runs. |
| `0x405A59AC` | `--verbose` | `hook_fb_swap` | `[FB_SWAP]` `disp_swap_buffers` — dumps prev/current framebuffer PNGs (`emu/frame_NNN_*.png`). |
| `0xFFFF1E00`… | `EMU_CHAIN_TRACE` | `hook_chain_trace` | Prints PC/LR/SP/CPSR at stub and ISR-chain addresses. |
| stub addrs | `EMU_EXTRA_CALLS` | (dynamic) | Per-spec stubs built by `build_call_chain`. |

## Memory hooks

| Range | Type | Handler | Condition | Purpose |
|---|---|---|---|---|
| all unmapped/protected | `UC_HOOK_MEM_UNMAPPED \| UC_HOOK_MEM_PROT` | `hook_mem_invalid` | always | Records `[FAULT]` lines (access, addr, size, value, PC); returns `False` → propagates `UcError`. |
| `0x81AB6628–0x81AB6630` | `UC_HOOK_MEM_WRITE` | `hook_disp_state_wr` | `--verbose` | `[DISP_WR]` display state struct writes (first 60). |
| `0x800F5200–0x80152E00+FB_BYTES` | `UC_HOOK_MEM_WRITE` | `hook_fb_write` | `--verbose` | `[FB_WR]` writes into the two ACME framebuffers (first 20). |
| `0x81D20000–0x81D40000` | `UC_HOOK_MEM_WRITE` | `hook_surf_write` | `--verbose` | `[SURF_WR]` surface-descriptor region writes (first 20). |

## Exception hook

| Type | Handler | Behavior |
|---|---|---|
| `UC_HOOK_INTR` | `hook_intr` | Prints intno, PC, LR, SP and top 12 stack words, then `emu_stop()`. |

## Invalid-instruction recovery (in main loop)

`UC_ERR_INSN_INVALID` in ARM (non-Thumb) state: if the word at PC matches a
co-processor `mcr`/`mrc` (`(word & 0x0F000010) == 0x0E000010`), the emulator
writes `0` to `Rd` (for `mrc`), counts `cp_skips`, advances PC by 4 and
continues — this skips unimplemented CP15 accesses.
