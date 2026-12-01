# Networking

Goal: give the guest real internet by hooking the BSD socket layer and
bridging DNS + TCP to host Python `socket` calls. Full findings:
`emu/NETWORK_BRIDGE_FINDINGS.md`.

## Architecture (confirmed)

```
Browser / apps
  └─ SCKT_*_REQ messages (ids below)
       └─ CM_SRVSCKT / SRVSCKT_TASK      task name @ va 0x4208B73F
            └─ BSD SCKT adapter          @ 0x406E9000–0x406EC000 (Thumb)
                 └─ BSD socket syscalls  (uipc_syscalls.c) @ ~0x406F2F40 (Thumb)
                      └─ BSD TCP/IP stack (uipc_socket.c / tcp_usrreq.c / udp_usrreq.c)
                           └─ PAM_NET_SRV + WLAN_TASK (bearer management)
   DNS = c-ares (ares_* symbols throughout)
```

## SRVSCKT_TASK message loop

`FUN_406e9474` @ `0x406E9474` (Thumb) — Ghidra-decompiled in
`sckt_region/adapter_decomp.txt`. OS-level message types seen at the loop:
`0x124`, `0x225`, `0x333`, `0x334` — **not** the `0x2Bxx` SCKT ids; the SCKT
id is believed to sit at msg offset `+2` (UNVERIFIED).

Runtime tracing: set `EMU_SCKT_TRACE=1` → `hook_sckt_msg` @ `0x406E94A0`
prints `R0` (msg type), `R1` (msg ptr) and first 48 msg bytes (≤3 per type).

### Socket table

`FUN_406e5bc4(id, sock)` @ `0x406E5BC4` scans **0x17 (23) entries, stride
0x20**.

## SCKT message ID table

File offset `0x1C4F878`, VA `0x41C4F878`; 8-byte entries `{u32 id, u32
name_ptr}`.

| id | name | id | name |
|---|---|---|---|
| `0x2B1E` | SCKT_SOCKET_REQ | `0x2B20` | SCKT_SENDTO_REQ |
| `0x2B1F` | SCKT_SOCKET_RESP | `0x2B21` | SCKT_SENDTO_RESP |
| `0x2B00` | SCKT_BIND_REQ | `0x2B22` | SCKT_RECVFROM_REQ |
| `0x2B01` | SCKT_BIND_RESP | `0x2B24` | SCKT_RECVFROM_RESP |
| `0x2B03` | SCKT_CLOSE_REQ | `0x2B25` | SCKT_INFORMATION_NTF |
| `0x2B04` | SCKT_CLOSE_RESP | `0x2B2A` | SCKT_NETWORKSTATUS_IND |
| `0x2B0C` | SCKT_GETSOCKNAME_REQ | `0x2B0F` | SCKT_GETSOCKOPT_REQ |
| `0x2B0D` | SCKT_GETSOCKNAME_RESP | `0x2B10` | SCKT_GETSOCKOPT_RESP |
| `0x2B1B` | SCKT_SETSOCKOPT_REQ | `0x2B1C` | SCKT_SETSOCKOPT_RESP |
| `0x2B2F` | SCKT_GETHOSTBYNAME_REQ | `0x2B30` | SCKT_GETHOSTBYNAME_RESP |
| — | | `0x2B31` | SCKT_FLOWCONTROL_NTF |

Notes:

- REQ→RESP is usually `id+1` (RECVFROM `0x2B22`→`0x2B24`).
- **No** explicit CONNECT/LISTEN/ACCEPT ids in the SCKT table — connection
  setup is implicit or via a separate protocol.
- A separate `TP_*` protocol (`0x737x` ids: `TP_CONNECT_REQ`, `TP_SEND_REQ`,
  `TP_RECV_NTF`, `TP_CLOSE_REQ`…) and `METHOD_*` ids exist above SCKT.

## BSD socket layer (uipc) — Thumb

Region `0x406F0000–0x40700000`; full decompiles in `sckt_region/`:
`bssock_decomp.txt` (484 lines), `uipc_decomp.txt` (9,766 lines, ~200 funcs),
`sockfuncs_decomp.txt`.

### Key function addresses

From `sckt_region/SockFuncs.java` + `NETWORK_BRIDGE_FINDINGS.md` (candidate
hook points for a Python `socket` bridge):

| Address | Suspected role |
|---|---|
| `0x406F2C76` | `socket()` |
| `0x406F2CE4` | socket-related helper (sockaddr alloc?) |
| `0x406F2D14` | sockaddr alloc/copy helper |
| `0x406F31BE` | socket option / ioctl-ish helper |
| `0x406F3272` | `connect()` |
| `0x406F3454` | `sendto()` |
| `0x406F3482` | `sendmsg()` (iovec send) |
| `0x406F3638` | `recvfrom()` |
| `0x406F3692` | `recvmsg()` (iovec recv) |
| `0x406F3738` | `setsockopt()` |
| `0x406F3AA2` | socket helper |
| `0x406F83B4` | `gethostbyname`-ish (takes `char *` name + out params) |
| `0x406F84A0` | (Ghidra: NOFUNC — needs `ForceFuncs.java`) |
| `0x406F8600` | socket call w/ 4 params |

`FUN_406f2c14` = fd→socket lookup (errors 9=EBADF, `0x26`); calls
`func_0x407e8c4c` (outside region) = real op dispatcher.

### Inert ELF libc syscall path

- libc ELF @ flash file offset `0x2538000`. `__syscall_*` stubs end in
  `udf #0x64`; syscall numbers: `socket=7 connect=9 send=36 recv=37
  gethostbyname=38 close=16`.
- Per-thread syscall pointer @ `0x801C0054` is `0` at idle → this path is
  **not** used by S40 services.
- Undef/SVC vector → kernel handler @ `0x41765C08` (ARM).

## Bearer / network-available

- "NET Wrapper" logs @ file off `0xAB8280`+: `NET_AVAILABLE_GET_REQ/RESP`,
  `MODEM_AVAILABLE_GET_RESP`, `NETWORKS_FOUND`, `NET_REG_STATUS_GET_REQ`…
- `SCKT_NETWORKSTATUS_IND` (`0x2B2A`) is how SCKT reports bearer state;
  `SCKT_NETWORK_OPENED`/`SCKT_NETWORK_UPDATED` strings exist.
- `bsd_socket_map_socket_net_avail_3gpp_bearer_to_bsd_3gpp_bearer` @ file
  off `0x1B63218`.

## Open items / next steps (from findings doc)

1. Find real SCKT dispatch — `0x2Bxx` ids are not `movw` immediates; likely a
   handler table indexed by msg id, or id at msg+2 under OS type `0x334`.
   Confirm via `EMU_SCKT_TRACE=1` runtime capture.
2. Get live traffic: stub bearer=connected so browser emits `SCKT_*_REQ`.
3. Choose hook layer:
   - (A) SCKT message handlers — semantic, but async req/resp injection hard.
   - (B) BSD socket C API — synchronous, easier ABI; **preferred** once the
     addresses above are pinned.
4. Bearer stub: force `NET_AVAILABLE`/`SCKT_NETWORKSTATUS_IND` = connected.
5. Implement Python `socket` bridge (cross-platform), test `http://example.com`.
