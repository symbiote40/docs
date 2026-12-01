# Firmware Internal Structures & Key Addresses

Guest-side data structures the emulator reads/writes. All DRAM addresses are
in the `0x80xxxxxx` cached alias.

## OS task table

- **Table pointer**: `*(u32 *)0x81A1EAA0` → base of task array.
- **Stride**: `0x13C` bytes per entry, up to ~85 entries.
- **Name pointer**: `[entry + 0x124]` → C string task name.
- **TCB words** (first 64 bytes read as 16 u32):
  - `tcb_w[1]` = run/schedule count
  - `tcb_w[2]` = task SP (used to scan stack for code pointers `0x40520000–0x42200000`)

Used by the end-of-run task dump (`[Task Table]` section).

## ICU ISR table

- **Base**: `0x80091D40`, **stride 8** bytes per IRQ number.
- `*(u32 *)(0x80091D40 + irq*8)` = ISR function address.
- IRQ enable registers: `0xE0000000 + irq*4` in `mmio_regs`.
- IRQ 51 gate: `(u32)0x80091D40 + 51*8` must be non-zero before the
  emulator alternates in CapCom0 ticks.

## Thread-name table (MTC)

- `*(u32 *)(0x41BA89B4 + tid*4)` → thread name string pointer.
  Used by `hook_mtc` (`[OS_TASK_START]`).

## MTC synchronization structs

Hooked by `hook_mtc_wait` (`0x4054F924`) / `hook_mtc_wait1` (`0x4054F28A`):

| Struct addr | `R7`/`R6` count | Slot poked | Extra |
|---|---|---|---|
| `0x41BAA99C` | 7 | `r5+0x14+3 = 0x02` | — |
| `0x41BAABF8` | 6 | `r5+0x14+1 = 0x02` (wait) / `0x01` (wait1) | — |
| `0x41BAAC54` | 4 | `r5+0x14+3` | — |
| `0x41BAAED4` | 2 | `r5+0x14+0/1` (`\x02\x02`) | `R7=0` → skip `os_msg_recv` |
| `0x41BAAF14` | 1 | `r5+0x14+0 = 0x02` | `R7=0` → skip recv |

## Key task / object addresses

| Address | Meaning |
|---|---|
| `0x81A0A864` | AT_APPL context pointer (fixed up before input injection; scratch `0x0000F100` fallback). `[p_at+0x88]` zeroed per injection. |
| `25` | `AT_APPL_SRV_TASK` thread ID — returned by spoofed `os_current_task_id()` during injections. |
| `0x81A26D60`, `0x81A26E10`, `0x81AB6B48` | `HW_DISPLAY_SEMS` — display semaphore addrs forced to `TX_NO_WAIT`/`TX_SUCCESS` by `hook_rf_selftest`. |
| `0x81B1F640` | Firmware 64-bit accumulator for the 4096 Hz RTC wrap (incremented `0x10000` on each `0xE4000040` rollover). |
| `0x81AB6628` | Display state/event struct (flags at `+0x2C`; `+0x2/+0x3` = DCC transfer-in-progress bytes for IRQ99). |
| `0x81B175C` → `0x801B175C` | **Display struct** — see [display-pipeline.md](display-pipeline.md). |
| `0x81D20000–0x81D40000` | Surface-descriptor region (verbose `[SURF_WR]` hook). |
| `0x800F5200`, `0x80152E00` | ACME framebuffer A/B (240×400×4 each). |
| `0x80091D40` | ICU ISR table (see above). |
| `0x41C4F878` | SCKT message-ID table in flash (VA; file off `0x1C4F878`). |
| `0x4208B73F` | `SRVSCKT_TASK` / `CM_SRVSCKT` name string. |
| `0x41B52C40` | PMIC/ASIC ID table — entry 0 = `0x0E`. |
| `0x801C0054` | Per-thread libc syscall pointer (0 → ELF syscall path inert). |
| `0x41765C08` | SVC/undef kernel handler (ARM). |

## Stack ranges used as heuristics

`hook_rf_selftest` applies the semaphore bypass when `SP` is in:

- `0x83F90000–0x83F91400` (always), or
- `0x81A84C38–0x81A85C00`, `0x83FB2EF8–0x83FB3C00`, `0x83FA8000–0x83FAC200`
  (only after `klog_count >= 6`)

`hook_touch_tid` treats `SP >= 0xFFFE0000` as the idle/TCM stack.

## Task names of interest

`UI_TASK`, `ACME_UPDATE_TASK`, `SRVSCKT_TASK`/`CM_SRVSCKT`, `SBIF_TASK`,
`MTC_CTRL_TASK`, `CORE_LO_TASK`, `AT_APPL_SRV_TASK`, `WLAN_TASK`,
`PAM_NET_SRV`, `TS_LP_TIMER` (IRQ 51 source), `TS_*` timer services.

`hook_tx_create` (verbose) highlights names containing:
`DISP, LCD, MTC, UI, GFX, VID, PMM, FILE, I2C, KEY, TOUCH`.
