# `FUN_0804dcfc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804dcfc` |
| Size | `0x26` bytes |
| Kind | leaf |
| Source | [`0804dcfc_FUN_0804dcfc.c`](../../../src/Process9/c/0804dcfc_FUN_0804dcfc.c) |

## Signature

```c
undefined4 * FUN_0804dcfc(undefined4 *param_1);
```

## Callers

- `080656a6 FUN_080656a6`
- `0806564a FUN_0806564a`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `0804dd24 undefined4`

## Decompiled body

```c
undefined4 * FUN_0804dcfc(undefined4 *param_1)

{
  int iVar1;
  
  iVar1 = DAT_0804dd24;
  *param_1 = DAT_0804dd24;
  param_1[1] = iVar1 + 0x60;
  param_1[2] = 0;
  param_1[4] = 0;
  param_1[3] = 0;
  param_1[6] = 0;
  param_1[5] = 0;
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
