# `fs`

ARM11 file system service: mounts SD/NAND, exposes FS: and AM: style sessions.

## Facts

| | |
|---|---|
| Entry | `00100000` |
| Functions | 1550 |
| Data objects | 2063 |
| `.text` bytes | 212912 |
| Language | `ARM:LE:32:v7` |
| Decompiled | 1550/1550 |
| Source | [`src/fs/c`](../../src/fs/c) |
| Symbols | [`symbols/fs.csv`](../../symbols/fs.csv) |

## Memory blocks

| block | start | end | size | flags |
|---|---|---|---|---|
| `.text` | `00100000` | `00133faf` | 212912 | `rx` |
| `.rodata` | `00134000` | `00135aff` | 6912 | `r` |
| `.data` | `00136000` | `0013622f` | 560 | `rw` |
| `.bss` | `00136230` | `00168c57` | 207400 | `rw` |

## Most called functions

- `FUN_0011e1a4` — 111 call sites
- `FUN_0011d932` — 76 call sites
- `wrap_ArbitrateAddress_00124dc8_0011e2e0` — 67 call sites
- `FUN_0011df04` — 59 call sites
- `wrap_ArbitrateAddress_0011dce8` — 56 call sites
- `wrap_wrap_ArbitrateAddress_0011dce8` — 55 call sites
- `FUN_0011be7c` — 42 call sites
- `FUN_0011dfec` — 39 call sites
- `FUN_0011dfb8` — 38 call sites
- `FUN_0011e0c0` — 31 call sites
- `Break` — 31 call sites
- `FUN_0011a914` — 30 call sites
- `FUN_0011e5d0` — 28 call sites
- `FUN_00119818` — 28 call sites
- `FUN_0011e32c` — 26 call sites

## Entry points (no direct callers)

- [`ctr_entry`](../functions/fs/00100000_ctr_entry.md) at `00100000`
- [`FUN_00100830`](../functions/fs/00100830_FUN_00100830.md) at `00100830`
- [`FUN_00100974`](../functions/fs/00100974_FUN_00100974.md) at `00100974`
- [`FUN_001009b0`](../functions/fs/001009b0_FUN_001009b0.md) at `001009b0`
- [`FUN_00100dcc`](../functions/fs/00100dcc_FUN_00100dcc.md) at `00100dcc`
- [`FUN_00100dec`](../functions/fs/00100dec_FUN_00100dec.md) at `00100dec`
- [`FUN_00100e66`](../functions/fs/00100e66_FUN_00100e66.md) at `00100e66`
- [`FUN_001014f8`](../functions/fs/001014f8_FUN_001014f8.md) at `001014f8`
- [`FUN_00101d78`](../functions/fs/00101d78_FUN_00101d78.md) at `00101d78`
- [`FUN_00101db0`](../functions/fs/00101db0_FUN_00101db0.md) at `00101db0`
- [`FUN_00101dd0`](../functions/fs/00101dd0_FUN_00101dd0.md) at `00101dd0`
- [`FUN_00101e08`](../functions/fs/00101e08_FUN_00101e08.md) at `00101e08`
- [`FUN_00101e48`](../functions/fs/00101e48_FUN_00101e48.md) at `00101e48`
- [`FUN_00101e6e`](../functions/fs/00101e6e_FUN_00101e6e.md) at `00101e6e`
- [`FUN_00101ec4`](../functions/fs/00101ec4_FUN_00101ec4.md) at `00101ec4`
- … 359 more (see the function index)

## Supervisor calls used

| svc | call sites |
|---|---|
| `0x32` | 86 |
| `0x23` | 10 |
| `0x18` | 5 |
| `0xc` | 2 |
| `0x24` | 2 |
| `0x3` | 1 |
| `0x49` | 1 |
| `0x22` | 1 |
| `0x3c` | 1 |
| `0x4a` | 1 |
| `0x37` | 1 |
| `0x25` | 1 |
| `0x2d` | 1 |
| `0x1` | 1 |
| `0x8` | 1 |
| `0x4f` | 1 |
| `0x21` | 1 |
| `0x2` | 1 |
| `0xa` | 1 |
| `0x9` | 1 |
| `0x2b` | 1 |
| `0xb` | 1 |
| `0x27` | 1 |
| `0x54` | 1 |
| `0x57` | 1 |
| `0x28` | 1 |
| `0x55` | 1 |
| `0x56` | 1 |
| `0x53` | 1 |

## Function index

All 1550 functions: [index](functions/fs/index.md).

