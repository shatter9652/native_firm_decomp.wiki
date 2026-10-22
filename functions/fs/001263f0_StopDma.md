# `StopDma`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `001263f0` |
| Size | `0x3c` bytes |
| Kind | wrapper (single call) |
| Source | [`001263f0_StopDma.c`](../../../src/fs/c/001263f0_StopDma.c) |

## Signature

```c
void nn::svc::StopDma(int *param_1);
```

## Callers

- `00130c08 StoreProcessDataCache`

## Callees

- `0011e1a8 Break`

## Supervisor calls

- `svc 0x56`
- `svc 0x23`

## Decompiled body

```c
void nn::svc::StopDma(int *param_1)

{
  if (*param_1 != 0) {
    software_interrupt(StopDma);
    if (*param_1 < 0) {
      Break();
    }
  }
  if (*param_1 != 0) {
    software_interrupt(CloseHandle);
    *param_1 = 0;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
