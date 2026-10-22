# `FUN_0010cfbe`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0010cfbe` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`0010cfbe_FUN_0010cfbe.c`](../../../src/fs/c/0010cfbe_FUN_0010cfbe.c) |

## Signature

```c
void FUN_0010cfbe(undefined4 param_1,undefined4 param_2);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `001194e0 FUN_001194e0`

## Decompiled body

```c
void FUN_0010cfbe(undefined4 param_1,undefined4 param_2)

{
  int *piVar1;
  
  piVar1 = (int *)FUN_001194e0();
  (**(code **)(*piVar1 + 0x10))(piVar1,param_2);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
