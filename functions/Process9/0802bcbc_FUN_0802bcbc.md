# `FUN_0802bcbc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802bcbc` |
| Size | `0x34` bytes |
| Kind | regular |
| Source | [`0802bcbc_FUN_0802bcbc.c`](../../../src/Process9/c/0802bcbc_FUN_0802bcbc.c) |

## Signature

```c
void FUN_0802bcbc(int *param_1);
```

## Callers

- `0802a220 FUN_0802a220`

## Callees

- `0805ed40 wrap_CloseHandle_0805ed40_0805ed40`
- `0802db40 FUN_0802db40`
- `0802db24 FUN_0802db24`

## Referenced data

- `0802bcf0 undefined4`
- `0802bcf4 undefined4`

## Decompiled body

```c
void FUN_0802bcbc(int *param_1)

{
  (**(code **)(*param_1 + 0x34))(param_1);
  *(undefined1 *)(param_1 + 10) = 0;
  param_1[0xd] = 0;
  param_1[0xb] = 0;
  FUN_0802db40(param_1[8]);
  FUN_0802db24(param_1[8]);
  wrap_CloseHandle_0805ed40_0805ed40(param_1 + 9);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
