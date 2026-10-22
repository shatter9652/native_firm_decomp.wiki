# `wrap_CloseHandle_08032fc4`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08032fc4` |
| Size | `0x14` bytes |
| Kind | wrapper (single call) |
| Source | [`08032fc4_wrap_CloseHandle_08032fc4.c`](../../../src/Process9/c/08032fc4_wrap_CloseHandle_08032fc4.c) |

## Signature

```c
void wrap_CloseHandle_08032fc4(int *param_1);
```

## Callers

- `0802ff82 FUN_0802ff82`

## Callees

- `08059f10 svc_CloseHandle`

## Decompiled body

```c
void wrap_CloseHandle_08032fc4(int *param_1)

{
  if (*param_1 != 0) {
    svc_CloseHandle();
    *param_1 = 0;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
