# `pm`

ARM11 process manager: creates, starts and terminates processes, owns their handles.

## Facts

| | |
|---|---|
| Entry | `00100000` |
| Functions | 144 |
| Data objects | 401 |
| `.text` bytes | 24376 |
| Language | `ARM:LE:32:v7` |
| Decompiled | 144/144 |
| Source | [`src/pm/c`](../../src/pm/c) |
| Symbols | [`symbols/pm.csv`](../../symbols/pm.csv) |

## Memory blocks

| block | start | end | size | flags |
|---|---|---|---|---|
| `.text` | `00100000` | `00105f37` | 24376 | `rx` |
| `.rodata` | `00106000` | `0010639b` | 924 | `r` |
| `.data` | `00107000` | `001071cf` | 464 | `rw` |
| `.bss` | `001071d0` | `0010a9d3` | 14340 | `rw` |

## Most called functions

- `wrap_ArbitrateAddress_00103ae8_00103658` — 18 call sites
- `FUN_001035e4` — 18 call sites
- `TerminateProcess` — 13 call sites
- `FUN_00103414` — 12 call sites
- `FUN_00103288` — 12 call sites
- `Break` — 11 call sites
- `FUN_00103710` — 10 call sites
- `FUN_0010352c` — 7 call sites
- `FUN_001031b0` — 7 call sites
- `FUN_00102d7c` — 6 call sites
- `wrap_ArbitrateAddress_0010308c` — 6 call sites
- `SetResourceLimitValues` — 5 call sites
- `FUN_00102c80` — 5 call sites
- `ArbitrateAddress` — 5 call sites
- `FUN_00103780` — 4 call sites

## Entry points (no direct callers)

- [`ctr_entry`](../functions/pm/00100000_ctr_entry.md) at `00100000`
- [`FUN_00101ed8`](../functions/pm/00101ed8_FUN_00101ed8.md) at `00101ed8`
- [`ExitThread`](../functions/pm/00103840_ExitThread.md) at `00103840`
- [`FUN_00103da0`](../functions/pm/00103da0_FUN_00103da0.md) at `00103da0`
- [`KernelSetState`](../functions/pm/00103e14_KernelSetState.md) at `00103e14`
- [`FUN_00103e64`](../functions/pm/00103e64_FUN_00103e64.md) at `00103e64`
- [`FUN_00103e98`](../functions/pm/00103e98_FUN_00103e98.md) at `00103e98`
- [`FUN_00103ee0`](../functions/pm/00103ee0_FUN_00103ee0.md) at `00103ee0`
- [`FUN_0010409c`](../functions/pm/0010409c_FUN_0010409c.md) at `0010409c`
- [`FUN_00104590`](../functions/pm/00104590_FUN_00104590.md) at `00104590`
- [`FUN_001047b0`](../functions/pm/001047b0_FUN_001047b0.md) at `001047b0`
- [`FUN_00104964`](../functions/pm/00104964_FUN_00104964.md) at `00104964`
- [`FUN_00104a90`](../functions/pm/00104a90_FUN_00104a90.md) at `00104a90`
- [`FUN_00104d40`](../functions/pm/00104d40_FUN_00104d40.md) at `00104d40`
- [`FUN_00104d78`](../functions/pm/00104d78_FUN_00104d78.md) at `00104d78`
- … 12 more (see the function index)

## Supervisor calls used

| svc | call sites |
|---|---|
| `0x32` | 16 |
| `0x23` | 9 |
| `0x79` | 5 |
| `0x76` | 5 |
| `0x7c` | 3 |
| `0x24` | 3 |
| `0x19` | 3 |
| `0x77` | 2 |
| `0x28` | 2 |
| `0x3` | 1 |
| `0x4a` | 1 |
| `0x4f` | 1 |
| `0x17` | 1 |
| `0x78` | 1 |
| `0x2a` | 1 |
| `0x33` | 1 |
| `0x2d` | 1 |
| `0x21` | 1 |
| `0x8` | 1 |
| `0x2` | 1 |
| `0x60` | 1 |
| `0x2b` | 1 |
| `0xa` | 1 |
| `0x18` | 1 |
| `0x22` | 1 |
| `0x12` | 1 |
| `0x3c` | 1 |
| `0x9` | 1 |
| `0x35` | 1 |
| `0x5` | 1 |
| `0x7` | 1 |
| `0x27` | 1 |
| `0x39` | 1 |

## Function index

All 144 functions: [index](functions/pm/index.md).

