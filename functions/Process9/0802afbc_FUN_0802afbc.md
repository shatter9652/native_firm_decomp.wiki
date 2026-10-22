# `FUN_0802afbc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802afbc` |
| Size | `0xe` bytes |
| Kind | wrapper (single call) |
| Source | [`0802afbc_FUN_0802afbc.c`](../../../src/Process9/c/0802afbc_FUN_0802afbc.c) |

## Signature

```c
void FUN_0802afbc(undefined4 *param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

- `080298bc FUN_080298bc`

## Callees

- `0802e76c FUN_0802e76c`

## Decompiled body

```c
void FUN_0802afbc(undefined4 *param_1,undefined4 param_2,undefined4 param_3)

{
  FUN_0802e76c(param_1,param_2,param_1[1],param_1[2],param_3);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
