# `sm`

ARM11 service manager: SRV: registration and lookup of named services.

## Facts

| | |
|---|---|
| Entry | `00100000` |
| Functions | 102 |
| Data objects | 246 |
| `.text` bytes | 16784 |
| Language | `ARM:LE:32:v7` |
| Decompiled | 102/102 |
| Source | [`src/sm/c`](../../src/sm/c) |
| Symbols | [`symbols/sm.csv`](../../symbols/sm.csv) |

## Memory blocks

| block | start | end | size | flags |
|---|---|---|---|---|
| `.text` | `00100000` | `0010418f` | 16784 | `rx` |
| `.rodata` | `00105000` | `00105247` | 584 | `r` |
| `.data` | `00106000` | `0010604f` | 80 | `rw` |
| `.bss` | `00106050` | `0010b197` | 20808 | `rw` |

## Most called functions

- `wrap_wrap_ArbitrateAddress` — 20 call sites
- `FUN_00101efc` — 20 call sites
- `Break` — 7 call sites
- `FUN_0010213c` — 7 call sites
- `FUN_00102030` — 7 call sites
- `FUN_00102458` — 6 call sites
- `FUN_00101f34` — 4 call sites
- `FUN_00101994` — 4 call sites
- `FUN_00102250` — 3 call sites
- `FUN_00102210` — 3 call sites
- `ReleaseSemaphore` — 3 call sites
- `FUN_0010189c` — 3 call sites
- `CreatePort` — 2 call sites
- `FUN_001024ac` — 2 call sites
- `GetProcessId` — 2 call sites

## Entry points (no direct callers)

- [`ctr_entry`](../functions/sm/00100000_ctr_entry.md) at `00100000`
- [`FUN_0010172c`](../functions/sm/0010172c_FUN_0010172c.md) at `0010172c`
- [`FUN_00102894`](../functions/sm/00102894_FUN_00102894.md) at `00102894`
- [`FUN_00102900`](../functions/sm/00102900_FUN_00102900.md) at `00102900`
- [`FUN_00102aa8`](../functions/sm/00102aa8_FUN_00102aa8.md) at `00102aa8`
- [`FUN_00102b78`](../functions/sm/00102b78_FUN_00102b78.md) at `00102b78`
- [`FUN_00102dfc`](../functions/sm/00102dfc_FUN_00102dfc.md) at `00102dfc`
- [`FUN_00102fb0`](../functions/sm/00102fb0_FUN_00102fb0.md) at `00102fb0`
- [`FUN_00103238`](../functions/sm/00103238_FUN_00103238.md) at `00103238`
- [`FUN_00103318`](../functions/sm/00103318_FUN_00103318.md) at `00103318`
- [`FUN_00103448`](../functions/sm/00103448_FUN_00103448.md) at `00103448`
- [`FUN_001034d8`](../functions/sm/001034d8_FUN_001034d8.md) at `001034d8`
- [`FUN_001035d0`](../functions/sm/001035d0_FUN_001035d0.md) at `001035d0`
- [`FUN_001036a8`](../functions/sm/001036a8_FUN_001036a8.md) at `001036a8`
- [`FUN_001037c8`](../functions/sm/001037c8_FUN_001037c8.md) at `001037c8`
- … 2 more (see the function index)

## Supervisor calls used

| svc | call sites |
|---|---|
| `0x23` | 6 |
| `0x3` | 1 |
| `0x4a` | 1 |
| `0x4f` | 1 |
| `0x2a` | 1 |
| `0x21` | 1 |
| `0x2` | 1 |
| `0x2b` | 1 |
| `0x48` | 1 |
| `0x27` | 1 |
| `0x22` | 1 |
| `0x16` | 1 |
| `0x3c` | 1 |
| `0x15` | 1 |
| `0x1` | 1 |
| `0x35` | 1 |
| `0x47` | 1 |

## Function index

All 102 functions: [index](functions/sm/index.md).

