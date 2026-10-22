# `FUN_0804dedc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804dedc` |
| Size | `0x14` bytes |
| Kind | leaf |
| Source | [`0804dedc_FUN_0804dedc.c`](../../../src/Process9/c/0804dedc_FUN_0804dedc.c) |

## Signature

```c
int * FUN_0804dedc(int *param_1);
```

## Callers

- `0802d0f8 FUN_0802d0f8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
int * FUN_0804dedc(int *param_1)

{
  if ((int *)*param_1 != (int *)0x0) {
    (**(code **)(*(int *)*param_1 + 4))();
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
