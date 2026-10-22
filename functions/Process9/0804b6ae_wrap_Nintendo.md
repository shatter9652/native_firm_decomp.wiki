# `wrap_Nintendo`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804b6ae` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`0804b6ae_wrap_Nintendo.c`](../../../src/Process9/c/0804b6ae_wrap_Nintendo.c) |

## Signature

```c
void wrap_Nintendo(undefined4 param_1,int param_2,uint param_3,int param_4,uint param_5);
```

## Callers

- `0804be4c FUN_0804be4c`

## Callees

- `0804b524 ref_Nintendo`

## Decompiled body

```c
void wrap_Nintendo(undefined4 param_1,int param_2,uint param_3,int param_4,uint param_5)

{
  ref_Nintendo(param_2,param_3,param_4,param_5);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
