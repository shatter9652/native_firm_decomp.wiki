# `wrap_ArbitrateAddress_14001d80`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14001d80` |
| Size | `0x38` bytes |
| Kind | wrapper (single call) |
| Source | [`14001d80_wrap_ArbitrateAddress_14001d80.c`](../../../src/loader/c/14001d80_wrap_ArbitrateAddress_14001d80.c) |

## Signature

```c
void wrap_ArbitrateAddress_14001d80(int param_1);
```

## Callers

- `14001994 FUN_14001994`
- `140037a0 FUN_140037a0`
- `140005ec FUN_140005ec`
- `140006a8 FUN_140006a8`
- `140007e8 FUN_140007e8`
- `14001294 FUN_14001294`

## Callees

- `14000d3c wrap_ArbitrateAddress`

## Decompiled body

```c
void wrap_ArbitrateAddress_14001d80(int param_1)

{
  int iVar1;
  undefined4 uVar2;
  
  iVar1 = coproc_movefrom_User_R_Thread_and_Process_ID();
  if (iVar1 != *(int *)(param_1 + 4)) {
    wrap_ArbitrateAddress(param_1);
    uVar2 = coproc_movefrom_User_R_Thread_and_Process_ID();
    *(undefined4 *)(param_1 + 4) = uVar2;
  }
  *(int *)(param_1 + 8) = *(int *)(param_1 + 8) + 1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
