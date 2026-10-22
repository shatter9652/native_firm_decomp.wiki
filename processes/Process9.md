# `Process9`

ARM9 privileged process: NAND/NOR access, title installation, ARM9 services.

## Facts

| | |
|---|---|
| Entry | `08028000` |
| Functions | 3903 |
| Data objects | 5536 |
| `.text` bytes | 418580 |
| Language | `ARM:LE:32:v7` |
| Decompiled | 3903/3903 |
| Source | [`src/Process9/c`](../../src/Process9/c) |
| Symbols | [`symbols/Process9.csv`](../../symbols/Process9.csv) |

## Memory blocks

| block | start | end | size | flags |
|---|---|---|---|---|
| `.text` | `08028000` | `0808e313` | 418580 | `rx` |
| `.rodata` | `0808e314` | `08094c8b` | 27000 | `r` |
| `.data` | `08094c8c` | `080959d3` | 3400 | `rw` |
| `.bss` | `080959d4` | `080fefff` | 431660 | `rw` |

## Most called functions

- `FUN_08061dbc` — 228 call sites
- `FUN_08061c06` — 170 call sites
- `FUN_08061be0` — 140 call sites
- `wrap_wrap_Break` — 107 call sites
- `FUN_0806190c` — 97 call sites
- `FUN_08061d5a` — 86 call sites
- `FUN_08061090` — 76 call sites
- `FUN_08061976` — 73 call sites
- `FUN_08061c28` — 65 call sites
- `FUN_08061d68` — 63 call sites
- `FUN_08061e90` — 60 call sites
- `FUN_08061cc8` — 55 call sites
- `thunk_FUN_08061114_0806110e` — 55 call sites
- `FUN_080616fe` — 53 call sites
- `FUN_08061c8c` — 50 call sites

## Entry points (no direct callers)

- [`ctr_entry`](../functions/Process9/08028000_ctr_entry.md) at `08028000`
- [`FUN_08028044`](../functions/Process9/08028044_FUN_08028044.md) at `08028044`
- [`FUN_080282a8`](../functions/Process9/080282a8_FUN_080282a8.md) at `080282a8`
- [`FUN_080282ce`](../functions/Process9/080282ce_FUN_080282ce.md) at `080282ce`
- [`FUN_080283b4`](../functions/Process9/080283b4_FUN_080283b4.md) at `080283b4`
- [`FUN_080285c4`](../functions/Process9/080285c4_FUN_080285c4.md) at `080285c4`
- [`FUN_080297a0`](../functions/Process9/080297a0_FUN_080297a0.md) at `080297a0`
- [`FUN_0802a560`](../functions/Process9/0802a560_FUN_0802a560.md) at `0802a560`
- [`FUN_0802cee4`](../functions/Process9/0802cee4_FUN_0802cee4.md) at `0802cee4`
- [`FUN_0802d230`](../functions/Process9/0802d230_FUN_0802d230.md) at `0802d230`
- [`FUN_0802d298`](../functions/Process9/0802d298_FUN_0802d298.md) at `0802d298`
- [`FUN_08031108`](../functions/Process9/08031108_FUN_08031108.md) at `08031108`
- [`FUN_08031270`](../functions/Process9/08031270_FUN_08031270.md) at `08031270`
- [`FUN_0803181a`](../functions/Process9/0803181a_FUN_0803181a.md) at `0803181a`
- [`FUN_080319bc`](../functions/Process9/080319bc_FUN_080319bc.md) at `080319bc`
- … 561 more (see the function index)

## Supervisor calls used

| svc | call sites |
|---|---|
| `0x18` | 4 |
| `0x23` | 2 |
| `0x24` | 2 |
| `0xc` | 2 |
| `0x14` | 1 |
| `0x28` | 1 |
| `0x54` | 1 |
| `0x17` | 1 |
| `0x1a` | 1 |
| `0xb` | 1 |
| `0x13` | 1 |
| `0x21` | 1 |
| `0x3c` | 1 |
| `0x8` | 1 |
| `0xa` | 1 |
| `0x25` | 1 |
| `0x50` | 1 |
| `0x51` | 1 |
| `0x9` | 1 |
| `0x1b` | 1 |
| `0x22` | 1 |
| `0x1c` | 1 |
| `0x37` | 1 |
| `0x19` | 1 |
| `0x27` | 1 |
| `0x57` | 1 |
| `0x52` | 1 |
| `0x55` | 1 |
| `0x56` | 1 |
| `0x7c` | 1 |

## Function index

All 3903 functions: [index](functions/Process9/index.md).

