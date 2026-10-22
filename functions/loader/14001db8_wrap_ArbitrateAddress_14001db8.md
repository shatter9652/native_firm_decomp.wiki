# `wrap_ArbitrateAddress_14001db8`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14001db8` |
| Size | `0x70` bytes |
| Kind | wrapper (single call) |
| Source | [`14001db8_wrap_ArbitrateAddress_14001db8.c`](../../../src/loader/c/14001db8_wrap_ArbitrateAddress_14001db8.c) |

## Signature

```c
void wrap_ArbitrateAddress_14001db8(int *param_1);
```

## Callers

- `14001994 FUN_14001994`
- `140037a0 FUN_140037a0`
- `140005ec FUN_140005ec`
- `140006a8 FUN_140006a8`
- `140007e8 FUN_140007e8`
- `14001294 FUN_14001294`

## Callees

- `14001be8 ArbitrateAddress`

## Referenced data

- `14001c50 undefined4`
- `140052f4 undefined4`

## Decompiled body

```c
void wrap_ArbitrateAddress_14001db8(int *param_1)

{
  bool bVar1;
  int iVar2;
  int iVar3;
  
  iVar2 = param_1[2];
  param_1[2] = iVar2 + -1;
  if (iVar2 + -1 != 0) {
    return;
  }
  param_1[1] = 0;
  do {
    iVar3 = *param_1;
    iVar2 = -iVar3;
    bVar1 = (bool)hasExclusiveAccess(param_1);
  } while (!bVar1);
  *param_1 = iVar2;
  if (iVar3 != -1 && 0 < iVar2) {
    nn::svc::ArbitrateAddress(*DAT_14001c50,param_1,0,1,0,0);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
