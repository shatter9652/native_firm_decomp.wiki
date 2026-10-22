# `wrap_CloseHandle_08032fb0_08032fb0`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08032fb0` |
| Size | `0x14` bytes |
| Kind | wrapper (single call) |
| Source | [`08032fb0_wrap_CloseHandle_08032fb0_08032fb0.c`](../../../src/Process9/c/08032fb0_wrap_CloseHandle_08032fb0_08032fb0.c) |

## Signature

```c
void wrap_CloseHandle_08032fb0_08032fb0(int *param_1);
```

## Callers

- `0802e27a FUN_0802e27a`
- `0802ff2a wrap_CloseHandle_08032fb0`

## Callees

- `08059f10 svc_CloseHandle`

## Decompiled body

```c
void wrap_CloseHandle_08032fb0_08032fb0(int *param_1)

{
  if (*param_1 != 0) {
    svc_CloseHandle();
    *param_1 = 0;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
