# `FUN_0802ccdc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802ccdc` |
| Size | `0x1c` bytes |
| Kind | leaf |
| Source | [`0802ccdc_FUN_0802ccdc.c`](../../../src/Process9/c/0802ccdc_FUN_0802ccdc.c) |

## Signature

```c
uint FUN_0802ccdc(uint param_1);
```

## Callers

- `0805cc62 FUN_0805cc62`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
uint FUN_0802ccdc(uint param_1)

{
  return param_1 << 0x18 | param_1 >> 0x18 | (param_1 & 0xff0000) >> 8 | (param_1 & 0xff00) << 8;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
