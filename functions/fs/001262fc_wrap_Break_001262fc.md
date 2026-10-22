# `wrap_Break_001262fc`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `001262fc` |
| Size | `0x34` bytes |
| Kind | wrapper (single call) |
| Source | [`001262fc_wrap_Break_001262fc.c`](../../../src/fs/c/001262fc_wrap_Break_001262fc.c) |

## Signature

```c
undefined4 wrap_Break_001262fc(undefined4 param_1,int param_2);
```

## Callers

- `0012e0a0 FUN_0012e0a0`

## Callees

- `0011e1a8 Break`

## Referenced data

- `00126330 undefined4`

## Decompiled body

```c
undefined4 wrap_Break_001262fc(undefined4 param_1,int param_2)

{
  if (param_2 != 1) {
    nn::svc::Break();
  }
  return DAT_00126330;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
