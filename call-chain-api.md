# Manual Function-Call Injection ("Call Chain")

The emulator can invoke arbitrary guest functions synchronously in thread
context — used for input injection and DCC event-source ISRs. This is the
primary "API" for extending the emulator.

## Constants

| Symbol | Address | Purpose |
|---|---|---|
| `CALL_STUB_BASE` | `0xFFFF1E00` | Start of stub area (in HIVEC/TCM tail, normally zero). |
| `CALL_MAGIC` | `0xFFFF2000` | Landing pad just past the stub area; final stub returns here. Contains `bx lr` (never executed). |
| Input scratch SP | `0xFFFEEC00` | Dedicated stack so injected calls never clobber a task stack. |

## Stub layout (0x40 bytes each, ARM state)

```
+0x00  ldr r0, [pc, #0x24]   ; or mov r0, r1 (nop) if arg unused
+0x04  ldr r1, [pc, #0x24]   ; ditto
+0x08  ldr r2, [pc, #0x24]   ; ditto
+0x0c  ldr lr,  [pc, #0x24]  ; -> literal at +0x38 (next target)
+0x10  ldr r12, [pc, #0x24]  ; -> literal at +0x3c (this func)
+0x14  bx   r12              ; call func
+0x18  padding (5 words)
+0x2c  r0 value   (literal)
+0x30  r1 value
+0x34  r2 value
+0x38  next target (next stub addr, or CALL_MAGIC)
+0x3c  func address
```

The called function's `POP {PC}`/`bx lr` returns into `LR`, which points at
the **next stub** — chaining N calls. The last returns to `CALL_MAGIC`, where
`hook_call_magic` restores the interrupted CPU context.

## `build_call_chain(funcs)`

Accepts a list of entries:

- bare int → call with untouched `R0–R2`
- `(func, r0, r1, r2)` tuple → preset argument registers (`None` = leave alone)

Writes the stub bytes to `CALL_STUB_BASE` and `bx lr` at `CALL_MAGIC`.

## `call_state`

`call_state[0]` is `None` or `(saved_regs_dict, saved_cpsr, saved_spsr, irq_num)`.
While set, `hook_touch_tid` knows a call-chain injection is in flight.
`hook_call_magic` restores all `REG_MAP` regs + CPSR/SPSR on return.

For IRQ delivery chains (`irq_num == 99`), `hook_call_magic` additionally:

1. Pokes `0x81AB662A = 0x01`, `0x81AB662B = 0x01` ("DCC transfer in progress"
   flags the IRQ99 ISR `0x4176E284` expects),
2. Re-enters IRQ mode (`CPSR = (old & ~0x3F) | 0x92`), sets `SPSR`,
   `LR = old_pc + 4`, `PC = 0xFFFF0018` — i.e., delivers the deferred IRQ99
   exception immediately after the call chain finishes.

## `EMU_EXTRA_CALLS` environment variable

Comma-separated `func:r0:r1[:r2]` specs appended to the next IRQ99 call
chain (`extra_call_queue`), e.g.:

```
EMU_EXTRA_CALLS=0x4176E200,0x4176E22C:0x1234:0x5678
```

## How input uses it

`inject_pending_touch()` (see [input-injection.md](input-injection.md)):

1. Pops one event from `pending_inputs`.
2. Saves all regs/CPSR/SPSR into `call_state`.
3. Builds a single-entry chain calling the `at_appl` notify function.
4. Sets `SP = 0xFFFEEC00`, `CPSR = (saved & ~0x20) | 0x80` (ARM state, IRQs
   masked), `PC = CALL_STUB_BASE`.
5. Main loop's `emu_start` picks it up; on `CALL_MAGIC` the context is
   restored and emulation continues where it left off.

Because the injection runs at the idle point with IRQs masked, it behaves
like a synchronous function call in "interrupt context" — the guest task
that was interrupted resumes afterwards.
