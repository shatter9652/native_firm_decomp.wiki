# `FUN_0803cfbc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803cfbc` |
| Size | `0x42` bytes |
| Kind | leaf |
| Source | [`0803cfbc_FUN_0803cfbc.c`](../../../src/Process9/c/0803cfbc_FUN_0803cfbc.c) |

## Signature

```c
int FUN_0803cfbc(int param_1,uint param_2);
```

## Callers

- `0805ac28 FUN_0805ac28`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
int FUN_0803cfbc(int param_1,uint param_2)

{
  return *(int *)((param_2 & 0xff) * 4 + param_1 + 0xc48) +
         (*(uint *)((param_2 >> 8 & 0xff) * 4 + param_1 + 0x848) ^
         *(int *)((param_2 >> 0x18) * 4 + param_1 + 0x48) +
         *(int *)((param_2 >> 0x10 & 0xff) * 4 + param_1 + 0x448));
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
