# `FUN_0804efbc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804efbc` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`0804efbc_FUN_0804efbc.c`](../../../src/Process9/c/0804efbc_FUN_0804efbc.c) |

## Signature

```c
void FUN_0804efbc(int *param_1,undefined2 param_2);
```

## Callers

- `0802a666 FUN_0802a666`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_0804efbc(int *param_1,undefined2 param_2)

{
  if (*param_1 != 0) {
    *(undefined2 *)param_1[1] = param_2;
    *param_1 = *param_1 + -1;
  }
  param_1[1] = param_1[1] + 2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
