# `wrap_CloseHandle`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802ffb4` |
| Size | `0xa` bytes |
| Kind | wrapper (single call) |
| Source | [`0802ffb4_wrap_CloseHandle.c`](../../../src/Process9/c/0802ffb4_wrap_CloseHandle.c) |

## Signature

```c
void wrap_CloseHandle(int param_1);
```

## Callers

- `0802e27a FUN_0802e27a`

## Callees

- `08032f94 wrap_CloseHandle_08032f94`

## Decompiled body

```c
void wrap_CloseHandle(int param_1)

{
  wrap_CloseHandle_08032f94((int *)(param_1 + 0x14));
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
