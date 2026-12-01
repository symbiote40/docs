# Input Injection

Touch and key events reach the guest by invoking `at_appl` notification
functions through the call-chain mechanism
([call-chain-api.md](call-chain-api.md)) at the RTOS idle point.

## Event sources

Events are queued into `pending_inputs` (a `deque`) by `enqueue_input()`,
which **coalesces consecutive touch MOVE (`state=1`) events** — only the
latest position is kept, so drags never build a stale backlog.

Two transports:

1. **GUI pipe** (when `--gui`): `emu/lcd_window.py` writes one JSON object
   per line to its stdout; the emulator reads the non-blocking fd
   (`gui_input_fd`) in `poll_input_events()`.
2. **JSONL file**: `emu/input_events.jsonl` — polled via `os.stat` offset
   tracking (`input_queue_path`). Also used when `lcd_window.py` runs
   standalone without `--pipe-input`.

## Event schema

### Touch

```json
{"type": "touch", "x": 120, "y": 200, "state": 0}
```

| Field | Meaning |
|---|---|
| `x`, `y` | LCD pixel coords, clamped to `[0, 239]` × `[0, 399]` |
| `state` | `0` = down/press, `1` = move/drag, `2` = up/release |

### Key

```json
{"type": "key", "code": 4869, "down": true}
```

| Field | Meaning |
|---|---|
| `code` | AT key code (`& 0xFFFF`) — see table below |
| `down` | `true` = press, `false` = release |

## Guest functions invoked

| Event | Function | Address | Mode |
|---|---|---|---|
| touch | `at_appl_isi_touch_ntf_x_y_send(x, y, state)` | `0x40E9660F` | Thumb (chain ORs T-bit handling via CPSR) |
| key down | `at_appl_isi_kbd_event_send` (press variant) | `0x40E96771` | Thumb |
| key up | `at_appl_isi_kbd_event_send` (release variant) | `0x40E967A1` | Thumb |

Stub args: touch passes `(tx, ty, tst)` in `R0–R2`; key passes `(kc, None, None)`.

## Supporting hacks

- **AT_APPL context pointer** `@ 0x81A0A864` (DRAM): if `0`, replaced with a
  scratch page `0x0000F100` (zeroed, 0x100 bytes). Otherwise `[p_at + 0x88]`
  is zeroed before injection.
- **`os_current_task_id()` spoof** @ `0x4092269A`: returns `25`
  (AT_APPL_SRV_TASK) when `call_state` is active and `SP >= 0xFFFE0000`.
- **Timestamp monotonicity**: `stm_counter` is bumped to at least
  `last_input_stm + 5000` (one 4096 Hz tick) between consecutive inputs so
  swipe-velocity math never divides by zero.
- **Rate limiting**: injections are spaced ≥ 2 IRQ ticks (~9.8 ms ≈ 100 Hz)
  so IRQ 3 (STM OS tick) and IRQ 51 (LP timer) both fire between events and
  UI_TASK / AT_APPL_SRV_TASK aren't starved.
- Move events are additionally throttled to one per IRQ tick and coalesced.

## Key codes (from `lcd_window.py`)

| Keysym / button | Code | Function |
|---|---|---|
| Power | `0xE001` | `send_key_tap` |
| Call / Send (F1) | `0xE005` | press+release |
| End / Home (Esc, Home) | `0xE006` | tap |
| Vol+ (`+`/`=`) | `0xE00A` | tap |
| Vol− (`-`) | `0xE00B` | tap |
| Lock / Wake (`l`) | `0xE056` | tap |

## GUI-side gesture mapping (`lcd_window.py`)

| Input | Guest event |
|---|---|
| Left click | touch down → release (`send_tap`, 32 ms hold) |
| Click & drag | touch down, move stream (16 ms throttle), release |
| Mouse wheel | vertical swipe; `Shift`+wheel = horizontal swipe |
| Arrow keys | move focus cursor (76×84 px grid; `Alt` = 16 px fine step) |
| `Enter`/`Space` | tap at cursor |
| `Shift`+Arrows | swipe/scroll in that direction |
| `Backspace` | tap Back softkey at `(205, 380)` |
| `q` | quit |

`send_swipe(x0,y0,x1,y1,steps=8)` emits down → 8 interpolated moves (12 ms
apart) → up.
