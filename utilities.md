# Utilities & Repo Layout

## Scripts

### `emu/extract_flash.py`

Parses FIASCO update packages and writes the flat flash image.

```bash
python3 emu/extract_flash.py   # run from repo root; reads Firmware/*.mcusw|*.ppm_i|*.image_i_*
```

- FIASCO tags: `0x54` (short records) and `0x5d` (long records, `0xFF` pad).
- Output: `emu/flash_40000000.bin`, base `0x40000000`, `0xFF`-filled.

### `emu/fdis.py`

Capstone disassembler over the flash image.

```bash
python3 emu/fdis.py <addr_hex> <count> [t]
# e.g. python3 emu/fdis.py 0x406e9474 30 t
```

- `t` → Thumb mode.
- Annotates `ldr`-literal loads with the resolved u32.

### `emu/lcd_window.py`

Standalone/emulator-spawned LCD window — see
[gui-protocol.md](gui-protocol.md).

## `emu/` directory contents

| Item | Type | Purpose |
|---|---|---|
| `xg223_emu.py` | main | Unicorn emulator (~1,540 lines) |
| `lcd_window.py` | GUI | Tkinter LCD + input source |
| `extract_flash.py` | tool | FIASCO → flat flash |
| `fdis.py` | tool | Flash disassembler |
| `flash_40000000.bin` | data | 106 MB flash image |
| `boot.snap`, `boot2.snap`, `home.snap`, `idle.snap` | data | CPU/RAM snapshots (~71 MB each) |
| `input_events.jsonl` | runtime | JSONL input queue (created on demand) |
| `fb_live.raw`, `fb_live0/1.raw`, `fb_final_*.png`, `cand_*.png`, `frame_*.png`, `hivec_tail.bin` | runtime | Framebuffer dumps / debug artifacts |
| `emu_*.log` | runtime | Historical run logs |
| `*_dbg.png`, `*.png` screenshots | runtime | UI verification captures |
| `NETWORK_BRIDGE_FINDINGS.md` | doc | Networking RE findings (see [networking.md](networking.md)) |
| `sckt_region/` | analysis | Ghidra scripts, extracted regions, decompile dumps |
| `ghidra_proj*/` | analysis | Ghidra project dirs |
| `docs/` | doc | **This documentation** (separate git repo) |

## `emu/sckt_region/` contents

See [ghidra-workflow.md](ghidra-workflow.md). TL;DR: `*.bin` region dumps,
`*.java` Ghidra scripts, `*_decomp.txt` / `*_funcs.txt` outputs.

## Top-level repo

```
Nokia_Asha_309_RM-843_059N952_08.22_V027/
├── Credits.txt
├── Driver/            # USB/flash drivers for the real device
├── Firmware/          # rm843__08.22.* FIASCO packages
└── emu/               # emulator + docs/
```
