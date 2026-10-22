# `wrap_CloseHandle_08032f94`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08032f94` |
| Size | `0x14` bytes |
| Kind | wrapper (single call) |
| Source | [`08032f94_wrap_CloseHandle_08032f94.c`](../../../src/Process9/c/08032f94_wrap_CloseHandle_08032f94.c) |

## Signature

```c
void wrap_CloseHandle_08032f94(int *param_1);
```

## Callers

- `0802ff4c FUN_0802ff4c`
- `0802ffb4 wrap_CloseHandle`

## Callees

- `08059f10 svc_CloseHandle`

## Decompiled body

```c
void wrap_CloseHandle_08032f94(int *param_1)

{
  if (*param_1 != 0) {
    svc_CloseHandle();
    *param_1 = 0;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
