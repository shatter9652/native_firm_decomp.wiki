# `wrap_ArbitrateAddress_001023e0`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `001023e0` |
| Size | `0x38` bytes |
| Kind | wrapper (single call) |
| Source | [`001023e0_wrap_ArbitrateAddress_001023e0.c`](../../../src/pxi/c/001023e0_wrap_ArbitrateAddress_001023e0.c) |

## Signature

```c
void wrap_ArbitrateAddress_001023e0(int param_1);
```

## Callers

- `001009f0 FUN_001009f0`
- `00102a04 FUN_00102a04`
- `0010253c FUN_0010253c`
- `001008e8 FUN_001008e8`
- `00102330 FUN_00102330`
- `001013fc FUN_001013fc`
- `001000ac ref_PxiFS0`
- `0010082c FUN_0010082c`

## Callees

- `00102d30 wrap_ArbitrateAddress_00102d30`

## Decompiled body

```c
void wrap_ArbitrateAddress_001023e0(int param_1)

{
  int iVar1;
  undefined4 uVar2;
  
  iVar1 = coproc_movefrom_User_R_Thread_and_Process_ID();
  if (iVar1 != *(int *)(param_1 + 4)) {
    wrap_ArbitrateAddress_00102d30(param_1);
    uVar2 = coproc_movefrom_User_R_Thread_and_Process_ID();
    *(undefined4 *)(param_1 + 4) = uVar2;
  }
  *(int *)(param_1 + 8) = *(int *)(param_1 + 8) + 1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
