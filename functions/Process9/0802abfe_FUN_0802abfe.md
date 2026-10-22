# `FUN_0802abfe`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802abfe` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`0802abfe_FUN_0802abfe.c`](../../../src/Process9/c/0802abfe_FUN_0802abfe.c) |

## Signature

```c
uint FUN_0802abfe(uint param_1,int param_2,uint param_3);
```

## Callers

- `08029c40 FUN_08029c40`
- `0805c824 FUN_0805c824`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
uint FUN_0802abfe(uint param_1,int param_2,uint param_3)

{
  return (param_1 & 0x3f) << 0x15 | 0xc8000000 | param_2 << 10 | param_3 & 0x3ff;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
