# X-GOLD 223 (Nokia Asha 309) Emulator — Reference Documentation

Reverse-engineering and emulation notes for `emu/xg223_emu.py`, a Unicorn Engine
ARM1176 emulator that boots the Nokia Asha 309 (RM-843) S40 firmware
(`Firmware/rm843__08.22.*`, build 059N952 / 08.22_V027) to a live, interactive UI.

## Documentation index

| File | Contents |
|---|---|
| [memory-map.md](memory-map.md) | Guest physical address space, DRAM aliasing, flash layout, PFOW overlay |
| [cli-and-snapshots.md](cli-and-snapshots.md) | Command-line options, positional limits, snapshot save/load format |
| [mmio-registers.md](mmio-registers.md) | Every emulated MMIO register: address, reset value, semantics |
| [firmware-patches.md](firmware-patches.md) | Binary patches (`mem_write` stubs) that bypass fatal asserts / deadlocks |
| [code-hooks.md](code-hooks.md) | Every `UC_HOOK_CODE` / `UC_HOOK_MEM` / `UC_HOOK_INTR` hook with address and purpose |
| [call-chain-api.md](call-chain-api.md) | Manual function-call injection mechanism (call stubs, `EMU_EXTRA_CALLS`) |
| [input-injection.md](input-injection.md) | Touch & key event API: JSONL format, guest functions called, key codes |
| [gui-protocol.md](gui-protocol.md) | Shared-memory framebuffer layout, GUI subprocess protocol, `lcd_window.py` |
| [display-pipeline.md](display-pipeline.md) | Framebuffers, display struct, G2D compositor emulation, DCC/MIPI panel |
| [networking.md](networking.md) | SCKT message IDs, SRVSCKT_TASK, BSD socket layer, bridge plan |
| [firmware-structures.md](firmware-structures.md) | OS internals: task table, ICU ISR table, thread names, key data addresses |
| [flash-pfow.md](flash-pfow.md) | NOR flash image, PFOW overlay controller register map |
| [ghidra-workflow.md](ghidra-workflow.md) | Headless Ghidra setup, extracted regions, analysis scripts |
| [utilities.md](utilities.md) | Helper scripts: `extract_flash.py`, `fdis.py`, snapshot files |
| [debugging.md](debugging.md) | Environment variables, trace output, poll detection, performance notes |

## Quick start

```bash
# Live UI from home-screen snapshot (~1s)
python3 emu/xg223_emu.py --load-snap emu/home.snap --gui --scale 2

# Boot from NOKIA logo snapshot (~40s)
python3 emu/xg223_emu.py --load-snap emu/boot2.snap --gui --scale 2

# Cold boot from flash
python3 emu/xg223_emu.py --gui
```

See [cli-and-snapshots.md](cli-and-snapshots.md) for all options.

## Key facts

- **CPU**: ARM1176JZF-S (ARMv6K), ARM/Thumb, Unicorn `UC_MODE_ARM`.
- **Flash**: XIP NOR at `0x40000000`, ~106 MB image (`emu/flash_40000000.bin`),
  extracted from FIASCO firmware packages by `emu/extract_flash.py`.
- **DRAM**: 64 MB at `0x80000000` plus uncached alias `0xA0000000` (same backing
  buffer — writes through either alias are coherent).
- **Display**: 240×400, 32 bpp XRGB8888/BGRA, double-buffered at
  `0x800F5200` / `0x80152E00`; a TPO MIPI-DBI panel is emulated via the DCC.
- **OS**: Nokia S40 / "AT" platform on ThreadX; UI rendered by ACME/G2D
  software compositor (hardware G2D registers are not modeled — the compositor
  is hooked in Python instead).
- **Input**: injected in thread context via ARM stub chain (see
  [call-chain-api.md](call-chain-api.md)) as `at_appl` touch/key notifications.
- **Networking**: BSD socket layer located at `0x406E9000–0x40700000` (Thumb);
  see [networking.md](networking.md) for the bridge plan.
