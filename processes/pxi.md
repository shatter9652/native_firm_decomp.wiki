# `pxi`

ARM11 PXI service: the inter-process SPI/GPIO bridge to the ARM9 side.

## Facts

| | |
|---|---|
| Entry | `00100000` |
| Functions | 109 |
| Data objects | 258 |
| `.text` bytes | 14404 |
| Language | `ARM:LE:32:v7` |
| Decompiled | 109/109 |
| Source | [`src/pxi/c`](../../src/pxi/c) |
| Symbols | [`symbols/pxi.csv`](../../symbols/pxi.csv) |

## Memory blocks

| block | start | end | size | flags |
|---|---|---|---|---|
| `.text` | `00100000` | `00103843` | 14404 | `rx` |
| `.rodata` | `00104000` | `001042bb` | 700 | `r` |
| `.data` | `00105000` | `0010504b` | 76 | `rw` |
| `.bss` | `0010504c` | `0011e723` | 104152 | `rw` |

## Most called functions

- `Break` — 10 call sites
- `FUN_001026b8` — 9 call sites
- `wrap_ArbitrateAddress_00102d30_001023e0` — 8 call sites
- `FUN_001023c0` — 8 call sites
- `FUN_00102740` — 4 call sites
- `FUN_00102418` — 4 call sites
- `FUN_001022dc` — 4 call sites
- `ArbitrateAddress` — 4 call sites
- `CreateEvent` — 3 call sites
- `FUN_00101cc4` — 2 call sites
- `FUN_00101fa8` — 2 call sites
- `FUN_00102098` — 2 call sites
- `FUN_00101fc4` — 2 call sites
- `FUN_00101fe0` — 2 call sites
- `wrap_UnbindInterrupt` — 2 call sites

## Entry points (no direct callers)

- [`ctr_entry`](../functions/pxi/00100000_ctr_entry.md) at `00100000`
- [`FUN_00100096`](../functions/pxi/00100096_FUN_00100096.md) at `00100096`
- [`FUN_001012d4`](../functions/pxi/001012d4_FUN_001012d4.md) at `001012d4`
- [`FUN_001013fc`](../functions/pxi/001013fc_FUN_001013fc.md) at `001013fc`
- [`FUN_00101cc8`](../functions/pxi/00101cc8_FUN_00101cc8.md) at `00101cc8`
- [`wrap_ArbitrateAddress_001028a4`](../functions/pxi/001028a4_wrap_ArbitrateAddress_001028a4.md) at `001028a4`
- [`ExitThread`](../functions/pxi/00102be4_ExitThread.md) at `00102be4`
- [`FUN_00102c5c`](../functions/pxi/00102c5c_FUN_00102c5c.md) at `00102c5c`
- [`FUN_00102eac`](../functions/pxi/00102eac_FUN_00102eac.md) at `00102eac`
- [`FUN_00102f08`](../functions/pxi/00102f08_FUN_00102f08.md) at `00102f08`
- [`FUN_00102ff8`](../functions/pxi/00102ff8_FUN_00102ff8.md) at `00102ff8`
- [`FUN_00103054`](../functions/pxi/00103054_FUN_00103054.md) at `00103054`
- [`FUN_0010307c`](../functions/pxi/0010307c_FUN_0010307c.md) at `0010307c`
- [`FUN_001030a4`](../functions/pxi/001030a4_FUN_001030a4.md) at `001030a4`
- [`FUN_00103134`](../functions/pxi/00103134_FUN_00103134.md) at `00103134`
- … 1 more (see the function index)

## Supervisor calls used

| svc | call sites |
|---|---|
| `0x23` | 12 |
| `0x24` | 8 |
| `0x32` | 5 |
| `0x18` | 2 |
| `0x3` | 1 |
| `0x4a` | 1 |
| `0x2d` | 1 |
| `0x13` | 1 |
| `0x8` | 1 |
| `0x16` | 1 |
| `0x22` | 1 |
| `0x14` | 1 |
| `0x25` | 1 |
| `0x3c` | 1 |
| `0x17` | 1 |
| `0x21` | 1 |
| `0x2` | 1 |
| `0x4f` | 1 |
| `0xa` | 1 |
| `0x50` | 1 |
| `0x9` | 1 |
| `0x2b` | 1 |
| `0x51` | 1 |
| `0x15` | 1 |

## Function index

All 109 functions: [index](functions/pxi/index.md).

