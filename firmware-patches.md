# Firmware Binary Patches

`xg223_emu.py` pokes Thumb/ARM machine code directly into flash before
emulation. All patches are re-applied on every run (including after
`--load-snap`, since flash is not serialized).

Conventions: `70 47` = `bx lr` (Thumb), `00 BF 00 BF` = `nop; nop` (Thumb),
`00 20 70 47` = `movs r0,#0; bx lr`.

## Fatal-assert / panic bypasses

These neutralize Nokia's `os_assert_fail` family so non-fatal-looking
firmware asserts don't halt the guest.

| Address | Patch | Original role |
|---|---|---|
| `0x4056A4EC` | `bx lr` | `os_assert_fail` |
| `0x40594934` | `bx lr` | fatal wrapper |
| `0x40521CD0` | `bx lr` | panic veneer |
| `0x40906F74` | `bx lr` | crashdump assert |
| `0x4052F732` | `bx lr` | `dam_rst_reset_generate` (reset generator) |
| `0x4057A29A` | `nop;nop` | `dam_batman.c` battery-manager fatal assert |
| `0x41561240` | `bx lr` | `drv_2g_ps_drivers` fatal assert → non-fatal return |

## Boot-flow patches

| Address | Patch | Purpose |
|---|---|---|
| `0x414F216C` | `bx lr` | 2G GSM baseband DSP & RF selftest fatal assert |
| `0x405F7B50` | `bx lr` | (paired) DSP/RF selftest path |
| `0x415D6B68` | `nop;nop` | Prevents `MTC_CTRL_TASK` suspension during `dam_opm_init`, so S40 UI/Display tasks launch |
| `0x4054F034` | `nop` (2 bytes) | `MTC:SU:PWRKEY press too short → PowerOff` `beq` neutralized; execution falls through to `0x4054F070` |
| `0x40E9674E` | `b 0x40E9676E` (`0x0E 0xE0`) | Skips AT_APPL auto-release timer so an injected touch DOWN returns cleanly |
| `0x406FFFA0` | `movs r0,#0; bx lr` | Short-circuits `SBIF_TASK` background flash GC step; otherwise `0x405A50A0` spins forever in `while(gc_step()!=0)` after ~26 s uptime |

## Display / DMA deadlock fixes

| Address | Patch | Purpose |
|---|---|---|
| `0x405862AE` | `nop;nop` | Unblocks UI_TASK display VSync/DMA-done semaphore wait after `disp_swap_buffers` |
| `0x4082ED68` | `nop; bl 0x4082ec3c` (`00 BF FF F7 67 FF`) | Immediately invokes the DCC DMA transfer-done handler after starting frame DMA so semaphore `0xfb` and ACME buffer-done callbacks fire (otherwise `ACME_UPDATE_TASK` deadlocks) |
| `0x40572BB6` | `nop;nop` | Additional semaphore wait bypass in display path |
| `0x405B3D98` | `nop;nop` | Unblocks ACME_UPDATE_TASK G2D blitter-done semaphore wait — safe because `hook_g2d_composite` runs synchronously |

## Boot ROM spoofing

| Address | Value | Purpose |
|---|---|---|
| `0x00401200` | `0x80500005` | Boot ROM version signature (4-byte LE) |
| `0x004025C0`, `0x004026E0`, `0x00402720`, `0x00402740` | `movs r0,#0; bx lr` | Boot ROM helper stubs return success |

## Misc one-time writes

| Address | Value | Purpose |
|---|---|---|
| `0x0000F000` | `0x0000F040` | Safe table pointer for uninitialized background task (companion to `hook_guard_410ea`) |

## Hardware-init order note

`MTC_WAIT`/`MTC_SYNC` hooks (see [code-hooks.md](code-hooks.md)) mark
subsystem-ready bytes in MTC synchronization structs so boot proceeds without
waiting for tasks that need real hardware.
