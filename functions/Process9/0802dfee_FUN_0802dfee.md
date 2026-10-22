# `FUN_0802dfee`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802dfee` |
| Size | `0x14` bytes |
| Kind | leaf |
| Source | [`0802dfee_FUN_0802dfee.c`](../../../src/Process9/c/0802dfee_FUN_0802dfee.c) |

## Signature

```c
int * FUN_0802dfee(int *param_1);
```

## Callers

- `08060374 FUN_08060374`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
int * FUN_0802dfee(int *param_1)

{
  if ((int *)*param_1 != (int *)0x0) {
    (**(code **)(*(int *)*param_1 + 4))();
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
