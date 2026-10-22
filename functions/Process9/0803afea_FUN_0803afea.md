# `FUN_0803afea`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803afea` |
| Size | `0x12` bytes |
| Kind | leaf |
| Source | [`0803afea_FUN_0803afea.c`](../../../src/Process9/c/0803afea_FUN_0803afea.c) |

## Signature

```c
undefined4 FUN_0803afea(int *param_1);
```

## Callers

- `0804400c ref_exe_016llx_firm`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_0803afea(int *param_1)

{
  if ((param_1 != (int *)0x0) && (*param_1 != 0)) {
    return 0;
  }
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
