# `wrap_CloseHandle_0803df48`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803df48` |
| Size | `0xc` bytes |
| Kind | wrapper (single call) |
| Source | [`0803df48_wrap_CloseHandle_0803df48.c`](../../../src/Process9/c/0803df48_wrap_CloseHandle_0803df48.c) |

## Signature

```c
int * wrap_CloseHandle_0803df48(int *param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `0805ed40 wrap_CloseHandle_0805ed40_0805ed40`

## Decompiled body

```c
int * wrap_CloseHandle_0803df48(int *param_1)

{
  wrap_CloseHandle_0805ed40_0805ed40(param_1);
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
