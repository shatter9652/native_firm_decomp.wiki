# `FUN_0805cabc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805cabc` |
| Size | `0xa` bytes |
| Kind | leaf |
| Source | [`0805cabc_FUN_0805cabc.c`](../../../src/Process9/c/0805cabc_FUN_0805cabc.c) |

## Signature

```c
void FUN_0805cabc(undefined4 *param_1,undefined4 *param_2);
```

## Callers

- `08073dd8 FUN_08073dd8`
- `08030c48 FUN_08030c48`
- `080741c8 FUN_080741c8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_0805cabc(undefined4 *param_1,undefined4 *param_2)

{
  undefined4 uVar1;
  
  uVar1 = *param_2;
  param_1[1] = param_2[1];
  *param_1 = uVar1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
