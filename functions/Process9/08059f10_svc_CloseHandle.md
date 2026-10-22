# `svc_CloseHandle`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08059f10` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`08059f10_svc_CloseHandle.c`](../../../src/Process9/c/08059f10_svc_CloseHandle.c) |

## Signature

```c
void svc_CloseHandle(void);
```

## Callers

- `0804fdf8 FUN_0804fdf8`
- `08032f94 wrap_CloseHandle_08032f94`
- `0802ab90 FUN_0802ab90`
- `08059fc4 wrap_CloseHandle_08059fc4_08059fc4`
- `0805ed40 wrap_CloseHandle_0805ed40_0805ed40`
- `08032fb0 wrap_CloseHandle_08032fb0_08032fb0`
- `08032fc4 wrap_CloseHandle_08032fc4`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x23`

## Decompiled body

```c
void svc_CloseHandle(void)

{
  software_interrupt(CloseHandle);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
