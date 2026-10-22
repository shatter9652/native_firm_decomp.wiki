# `FUN_0805abbc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805abbc` |
| Size | `0x8` bytes |
| Kind | wrapper (single call) |
| Source | [`0805abbc_FUN_0805abbc.c`](../../../src/Process9/c/0805abbc_FUN_0805abbc.c) |

## Signature

```c
void FUN_0805abbc(int param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

- `0805b1d4 FUN_0805b1d4`
- `08070de2 FUN_08070de2`

## Callees

- `0805b834 FUN_0805b834`

## Decompiled body

```c
void FUN_0805abbc(int param_1,undefined4 param_2,undefined4 param_3)

{
  FUN_0805b834(param_1,param_2,param_3);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
