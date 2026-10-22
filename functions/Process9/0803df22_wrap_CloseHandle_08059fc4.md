# `wrap_CloseHandle_08059fc4`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803df22` |
| Size | `0x8` bytes |
| Kind | wrapper (single call) |
| Source | [`0803df22_wrap_CloseHandle_08059fc4.c`](../../../src/Process9/c/0803df22_wrap_CloseHandle_08059fc4.c) |

## Signature

```c
void wrap_CloseHandle_08059fc4(int *param_1);
```

## Callers

- `08074dec FUN_08074dec`

## Callees

- `08059fc4 wrap_CloseHandle_08059fc4_08059fc4`

## Decompiled body

```c
void wrap_CloseHandle_08059fc4(int *param_1)

{
  wrap_CloseHandle_08059fc4_08059fc4(param_1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
