# `wrap_CloseHandle_08032fb0`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802ff2a` |
| Size | `0xa` bytes |
| Kind | wrapper (single call) |
| Source | [`0802ff2a_wrap_CloseHandle_08032fb0.c`](../../../src/Process9/c/0802ff2a_wrap_CloseHandle_08032fb0.c) |

## Signature

```c
void wrap_CloseHandle_08032fb0(int param_1);
```

## Callers

- `0802e27a FUN_0802e27a`

## Callees

- `08032fb0 wrap_CloseHandle_08032fb0_08032fb0`

## Decompiled body

```c
void wrap_CloseHandle_08032fb0(int param_1)

{
  wrap_CloseHandle_08032fb0_08032fb0((int *)(param_1 + 4));
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
