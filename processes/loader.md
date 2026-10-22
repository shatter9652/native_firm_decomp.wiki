# `loader`

ARM11 loader: brings up the first user processes and hands control to pm.

## Facts

| | |
|---|---|
| Entry | `14000000` |
| Functions | 105 |
| Data objects | 259 |
| `.text` bytes | 14488 |
| Language | `ARM:LE:32:v7` |
| Decompiled | 105/105 |
| Source | [`src/loader/c`](../../src/loader/c) |
| Symbols | [`symbols/loader.csv`](../../symbols/loader.csv) |

## Memory blocks

| block | start | end | size | flags |
|---|---|---|---|---|
| `.text` | `14000000` | `14003897` | 14488 | `rx` |
| `.rodata` | `14004000` | `14004363` | 868 | `r` |
| `.data` | `14005000` | `1400533f` | 832 | `rw` |
| `.bss` | `14005340` | `14006443` | 4356 | `rw` |

## Most called functions

- `Break` — 10 call sites
- `wrap_ArbitrateAddress_14001db8` — 6 call sites
- `wrap_wrap_ArbitrateAddress` — 6 call sites
- `FUN_14001c7c` — 4 call sites
- `FUN_14001adc` — 3 call sites
- `ArbitrateAddress` — 3 call sites
- `FUN_140018e4` — 3 call sites
- `FUN_1400187c` — 2 call sites
- `FUN_1400169c` — 2 call sites
- `FUN_14001c90` — 2 call sites
- `FUN_14001d64` — 2 call sites
- `SleepThread` — 2 call sites
- `wrap_Break_14001c54` — 2 call sites
- `wrap_ArbitrateAddress` — 2 call sites
- `FUN_14001b70` — 2 call sites

## Entry points (no direct callers)

- [`ctr_entry`](../functions/loader/14000000_ctr_entry.md) at `14000000`
- [`FUN_14001294`](../functions/loader/14001294_FUN_14001294.md) at `14001294`
- [`FUN_14001344`](../functions/loader/14001344_FUN_14001344.md) at `14001344`
- [`FUN_14001e84`](../functions/loader/14001e84_FUN_14001e84.md) at `14001e84`
- [`FUN_14002060`](../functions/loader/14002060_FUN_14002060.md) at `14002060`
- [`FUN_14002150`](../functions/loader/14002150_FUN_14002150.md) at `14002150`
- [`FUN_140021ac`](../functions/loader/140021ac_FUN_140021ac.md) at `140021ac`
- [`FUN_14002200`](../functions/loader/14002200_FUN_14002200.md) at `14002200`
- [`wrap_Break_14002258`](../functions/loader/14002258_wrap_Break_14002258.md) at `14002258`
- [`FUN_14002c5c`](../functions/loader/14002c5c_FUN_14002c5c.md) at `14002c5c`
- [`FUN_14002fc0`](../functions/loader/14002fc0_FUN_14002fc0.md) at `14002fc0`

## Supervisor calls used

| svc | call sites |
|---|---|
| `0x32` | 18 |
| `0x23` | 8 |
| `0x28` | 2 |
| `0x3` | 1 |
| `0x4a` | 1 |
| `0x4f` | 1 |
| `0x2d` | 1 |
| `0x21` | 1 |
| `0x2` | 1 |
| `0xa` | 1 |
| `0x2b` | 1 |
| `0x73` | 1 |
| `0x75` | 1 |
| `0x1` | 1 |
| `0x22` | 1 |
| `0x3c` | 1 |
| `0x24` | 1 |

## Function index

All 105 functions: [index](functions/loader/index.md).

