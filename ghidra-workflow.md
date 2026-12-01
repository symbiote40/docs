# Ghidra Workflow

Static analysis of the firmware is done with headless Ghidra on extracted
binary regions. All scripts live in `emu/sckt_region/`.

## Environment

- Ghidra 12.2 via Homebrew.
- Requires JDK 25: `PATH=/opt/homebrew/opt/openjdk@25/bin:$PATH`.
- Projects: `emu/ghidra_proj/`, `emu/ghidra_proj2/`, `emu/ghidra_proj3/`.

## Extracted regions (`emu/sckt_region/*.bin`)

| File | Size | Guest base | Mode | Contents |
|---|---|---|---|---|
| `sckt.bin` | 192 KB (`0x30000`) | `0x406E0000` | **Thumb** (preScript sets TMode=1) | SRVSCKT adapter `0x406E9000–0x406EC000` + BSD socket area |
| `uipc2.bin` | 96 KB | `0x407D9000`-ish | Thumb | Second uipc/BSD region (`FUN_407d9xxx`) |
| `pubapi.bin` | 64 KB | `0x40710000` | Thumb | Public API region (`FUN_4071xxxx`) |

Region extraction: `flash[base - 0x40000000 : +size]` written to `.bin`;
Ghidra imports at the matching base address.

## Analysis scripts (`emu/sckt_region/*.java`)

| Script | Purpose |
|---|---|
| `SetThumb.java` | preScript — marks the program Thumb mode before analysis |
| `ListFuncs.java` | Lists all functions → `funcs.txt` (587 entries) |
| `ListInstr.java` | Dumps instructions in a range |
| `ForceFuncs.java` | Forces function creation at addresses Ghidra missed (e.g. `0x406F84A0`) |
| `DecompileFuncs.java` | Decompiles a hardcoded address list |
| `DecompileRange.java` | Decompiles all functions in a range (default `0x40710000–0x40720000`) |
| `SockFuncs.java` | Decompiles the BSD socket candidate list (see [networking.md](networking.md)) |
| `import_headless.py` | Jython-style postScript: decompiles SRVSCKT functions `0x406E9474`, `0x406E742C`, `0x406E5DF6`, `0x406E5D54`, `0x406E609E`, `0x406E5BC4`, `0x406E60B0`, `0x406E612C` |

## Running headless

```bash
export PATH=/opt/homebrew/opt/openjdk@25/bin:$PATH
analyzeHeadless emu/ghidra_proj ScktProj \
    -process sckt.bin \
    -scriptPath emu/sckt_region \
    -postScript <Script>.java [args] \
    -noanalysis
```

- `-process sckt.bin` selects the imported program.
- `-postScript` runs after (or without) auto-analysis; use `-preScript
  SetThumb.java` on first import to get Thumb mode right.
- Script `println` output lands on stdout / the `.txt` decompile dumps.

## Output files

| File | Contents |
|---|---|
| `funcs.txt` | 587 function addresses (`0x406E002C FUN_406e002c` …) |
| `adapter_decomp.txt` | Decompile of `0x406E9000`–`0x406EA9F8` (~2,691 lines) — SCKT adapter |
| `bssock_decomp.txt` | `0x406F2AE4`+ BSD socket helpers (484 lines) |
| `sockfuncs_decomp.txt` | The 14 socket-candidate functions (546 lines) |
| `uipc_decomp.txt` | ~200 uipc/BSD functions (9,766 lines) |
| `uipc2_sock_decomp.txt` | `0x407D9xxx` region decompiles |
| `pubapi_decomp.txt` | `0x4071xxxx` public API decompiles (10,306 lines) |
| `pubapi_funcs.txt` | Function list for that region |
| `uipc2_funcs.txt` | Function list for `uipc2` region |

## Disassembly helper

`emu/fdis.py` — quick Capstone disassembly straight from the flash image:

```bash
python3 emu/fdis.py 0x406F2C76 20 t   # 20 Thumb insns at VA
python3 emu/fdis.py 0x40520400 10     # ARM mode
```

(`t` as third arg = Thumb; `rd32` resolves `ldr pc`-relative literals.)
