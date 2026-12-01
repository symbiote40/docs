# MMIO Register Reference

The whole `0xE0000000–0xEFFFFFFF` window is mapped to Python callbacks
`mmio_read()` / `mmio_write()`. Unknown addresses read `0` (or the last
written value stored in `mmio_regs`) and writes are recorded. In `--verbose`
mode every access is logged and repeated polling of one `(addr, PC)` pair
100,000 times triggers `[POLL_DETECT]` + `emu_stop()`.

`mmio_regs` is a plain `dict` — any written address is stored and returned on
subsequent reads unless a fast path or special case overrides it.

## Interrupt controller (ICU) — `0xE0000xxx`

| Address | R/W | Value / behavior |
|---|---|---|
| `0xE0000470` | R/W | ICU priority/mask register — **fast path** (~95 % of MMIO traffic). Backed by `icu_470[0]`; reads return the cached value, writes store it. |
| `0xE0000480` | W | IRQ acknowledge. Stored; if bit 0 set, `pending_irq[0] = None`. |
| `0xE0000484` | R | Returns the pending IRQ number (`pending_irq[0]`), or `0`. |
| `0xE0000488` | R | Returns `1` if an IRQ is pending, else `0`. |
| `0xE0000000 + irq*4` | R/W | Per-IRQ enable registers (indexed by IRQ number). |

The guest's ICU ISR table is at `0x80091D40`, stride 8 bytes per IRQ (see
[firmware-structures.md](firmware-structures.md)).

## System timers

| Address | R/W | Value / behavior |
|---|---|---|
| `0xE4500010`–`0xE4500030` | R | STM free-running counter @ 20.48 MHz. Each read adds 500 to `stm_counter[0]` (lazy timekeeping between IRQ ticks). |
| `0xE4500040` | R | STM compare register 0 (read via `mmio_regs`). |
| `0xE4000040` | R | 4096 Hz 16-bit RTC/GPTU counter = `(stm_counter // 5000) & 0xFFFF`. On 16-bit wrap the emulator adds `0x10000` to the firmware's 64-bit accumulator at DRAM `0x81B1F640`. Feeds `os_time_get()` touch/scroll timestamps. |
| `0xE4000088` | R/W | CapCom0 MIS (missed/interrupt status). Write `0xE400008C` (ICR) clears bits: `regs[0xE4000088] &= ~value`. IRQ 51 path sets bit `0x04`. |
| `0xE400008C` | W | CapCom0 ICR — see above. |

## Clock / power / reset

| Address | R/W | Value / behavior |
|---|---|---|
| `0xE49010A4` | R | `0x00002000` — CGU PLL2 reset state. |
| `0xE49010C8` | R | `0x00112000` — CGU PLL lock status. |
| `0xE49030B4` | R | `0x00111001` — CGU clock status (bits 0,12,16,20 ready). |
| `0xE49030E4` | R | `0x00000010` — CGU clock status bit 4 ready. |
| `0xE4B80000` / `0xE2400000` | W | Infineon X-GOLD CLC (+0x00): bit2 set → `CLC_STAT`(+0x08) = `0x02`; bit3 set → `= 0x00`. Applies to any offset-0 write on those pages. |
| `0xE1200000` | W | Writes update `0xE1200008`: `(value & 6) ? 2 : (value & 1) ? 1 : 0`. |
| `0xE1200008` | R | `0x00000003` (also forced by handshake above). |

## Memory / bus controllers

| Address | R/W | Value / behavior |
|---|---|---|
| `0xE9300364` | R | `0x00FFFF00` — LPDDR2 controller status: all done. |
| `0xE930009C` | R | `0x03030303` — LPDDR2 MRR: Elpida manufacturer ID. |
| `0xE9200xxx` | R | PL310 L2 cache controller: offsets `0x730`, `0x77C`, `0x7BC`, `0x7FC` return `0`; all other offsets read `mmio_regs` (0). |

## Peripheral status blocks

| Address | R/W | Value / behavior |
|---|---|---|
| `0xE4300014` | R/W | Status reg, bit 15 = ready. Handshake with `0xE4300010`: writing bit4 (`0x10`) to `0xE4300010` **clears** bit15 of `0xE4300014`; clearing it **sets** bit15. |
| `0xE4300010` | W | See handshake above. |
| `0xE440007C` | R | `0x00000080` — TSMU status: bit 7 ready. |
| `0xE4400080`–`0xE44000E4` | R | TSMU sensor data registers: each read bumps `stm_counter` by 17 and returns `0x200 + (stm_counter & 0xFF)` (slowly drifting fake sensor values). |
| `0xE3301000` | R | `0x00001000` — DSP/Modem mailbox: DSP booted & ready. |
| `0xE330100A` | R | Normally `0x0000FFF2` (ack). **Exception**: when `PC == 0x405E4C52`, returns `R7 & 0xFFFF` (caller-supplied value passthrough). |

## SDHCI — `0xE1400000`

| Address | R/W | Value / behavior |
|---|---|---|
| `0xE140002C` | R/W | Clock Control. Writing with bit0 set forces bit1 (`value \| 2`) — internal clock enabled. Other SDHCI registers fall through to `mmio_regs` (0). **SD card emulation not yet implemented** (see project notes). |

## DCC / MIPI-DBI display — `0xE100xxxx`

Every access in the `0xE1000000` page increments `dcc_reads`/`dcc_writes`.

| Address | R/W | Value / behavior |
|---|---|---|
| `0xE100009C` | R | `0x00000004` — MIPI-DBI RX FIFO level (ready). |
| `0xE10000B4` | R | `0x00000010` — DCC status: bit 4 → "transfer done" event code. |
| `0xE10000C0` | R | `0x00000200` — DCC RIS/status: bit 9 → transfer/command done. Restored to this on snapshot load. |
| `0xE1008000` | W | DCC command register. `value & 0xFF` latches `dcc_rx_cmd` (the panel command byte for subsequent `0xE100C000` reads) and `dcc_last_cmd`. |
| `0xE100C000` | R | DCC data read — returns the emulated TPO 240×400 panel response for the last command: `0xDA/0xDB/0xDC` → RDID bytes `1/2/3`; DCS get-status commands → see `dcc_panel_reads` table below; anything else → `0`. |

### Panel command responses (`dcc_panel_reads`)

| Cmd | Meaning | Value |
|---|---|---|
| `0x05` | GET_ERROR_COUNT_ON_DSI | `0x00` |
| `0x09` | GET_DISPLAY_STATUS | `0x00` |
| `0x0A` | GET_POWER_MODE | `0x00` |
| `0x0B` | GET_ADDRESS_MODE | `0x00` |
| `0x0C` | GET_PIXEL_FORMAT | `0x55` (16-bit RGB565) |
| `0x0D` | GET_DISPLAY_MODE | `0x00` |
| `0x0E` | GET_SIGNAL_MODE | `0x00` |
| `0x0F` | GET_DIAGNOSTIC_RESULT | `0x00` |
| `0x56` | READ_CABC | `0x00` |

RDID: `0xDA→0x01`, `0xDB→0x02`, `0xDC→0x03` (`dcc_panel_ids`).

## XTI trace channels — `0x18400000–0x18C00000`

- `--verbose`: mapped as MMIO; every write appends `value & 0xFF` to
  `trace_buf` when printable (32–126, `\n`, `\r`, `\t`), flushing `[XTI]`
  log lines. Reads return 0.
- Non-verbose: mapped as plain RAM (zero-cost).

## `mmio_regs` initial values

```python
0xE49010A4: 0x00002000   # CGU PLL2 reset state
0xE9300364: 0x00FFFF00   # LPDDR2 status
0xE930009C: 0x03030303   # LPDDR2 MRR / Elpida ID
0xE4300014: 0x00008000   # status bit15 ready
0xE3301000: 0x00001000   # DSP mailbox ready
0xE330100A: 0x0000FFF2   # DSP mailbox ack
0xE440007C: 0x00000080   # TSMU ready
0xE100009C: 0x00000004   # DCC RX FIFO level
0xE10000B4: 0x00000010   # DCC status bit4
0xE10000C0: 0x00000200   # DCC RIS bit9
0xE1200008: 0x00000003   # XTI/peripheral status
0xE49030B4: 0x00111001   # CGU clock status
0xE49030E4: 0x00000010   # CGU clock status bit4
```
