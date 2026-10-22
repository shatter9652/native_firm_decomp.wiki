# `wrap_CloseHandle_08059fc4_08059fc4`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08059fc4` |
| Size | `0x16` bytes |
| Kind | wrapper (single call) |
| Source | [`08059fc4_wrap_CloseHandle_08059fc4_08059fc4.c`](../../../src/Process9/c/08059fc4_wrap_CloseHandle_08059fc4_08059fc4.c) |

## Signature

```c
int * wrap_CloseHandle_08059fc4_08059fc4(int *param_1);
```

## Callers

- `0803df22 wrap_CloseHandle_08059fc4`

## Callees

- `08059f10 svc_CloseHandle`

## Decompiled body

```c
int * wrap_CloseHandle_08059fc4_08059fc4(int *param_1)

{
  if (*param_1 != 0) {
    svc_CloseHandle();
    *param_1 = 0;
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
