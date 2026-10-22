# `FUN_0805ccbc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805ccbc` |
| Size | `0x2e` bytes |
| Kind | leaf |
| Source | [`0805ccbc_FUN_0805ccbc.c`](../../../src/Process9/c/0805ccbc_FUN_0805ccbc.c) |

## Signature

```c
void FUN_0805ccbc(undefined4 *param_1);
```

## Callers

- `0806f770 FUN_0806f770`
- `08065acc FUN_08065acc`
- `08056944 FUN_08056944`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_0805ccbc(undefined4 *param_1)

{
  *param_1 = 0;
  param_1[1] = 0;
  param_1[3] = 0;
  param_1[2] = 0;
  param_1[5] = 0;
  param_1[4] = 0;
  param_1[7] = 0;
  param_1[8] = 0;
  param_1[9] = 0;
  param_1[10] = 0;
  param_1[0xb] = 0;
  param_1[6] = 0xffffffff;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
