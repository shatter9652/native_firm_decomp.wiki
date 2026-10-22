# `wrap_CloseHandle_0805ed40_0805ed40`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805ed40` |
| Size | `0x14` bytes |
| Kind | wrapper (single call) |
| Source | [`0805ed40_wrap_CloseHandle_0805ed40_0805ed40.c`](../../../src/Process9/c/0805ed40_wrap_CloseHandle_0805ed40_0805ed40.c) |

## Signature

```c
void wrap_CloseHandle_0805ed40_0805ed40(int *param_1);
```

## Callers

- `0805a6c2 FUN_0805a6c2`
- `0803df48 wrap_CloseHandle_0803df48`
- `080317d0 wrap_CloseHandle_0805ed40`
- `0802868c FUN_0802868c`
- `0802ac18 FUN_0802ac18`
- `0802bcbc FUN_0802bcbc`

## Callees

- `08059f10 svc_CloseHandle`

## Decompiled body

```c
void wrap_CloseHandle_0805ed40_0805ed40(int *param_1)

{
  if (*param_1 != 0) {
    svc_CloseHandle();
    *param_1 = 0;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
