# `wrap_ArbitrateAddress`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00102d04` |
| Size | `0x74` bytes |
| Kind | wrapper (single call) |
| Source | [`00102d04_wrap_ArbitrateAddress.c`](../../../src/pm/c/00102d04_wrap_ArbitrateAddress.c) |

## Signature

```c
int wrap_ArbitrateAddress(int *param_1,int param_2);
```

## Callers

- `00103288 FUN_00103288`
- `0010167c TerminateProcess`

## Callees

- `00102cec ArbitrateAddress`

## Referenced data

- `00102d78 undefined4`
- `0010716c undefined4`

## Decompiled body

```c
int wrap_ArbitrateAddress(int *param_1,int param_2)

{
  bool bVar1;
  int iVar2;
  int iVar3;
  
  do {
    iVar3 = *param_1;
    iVar2 = (int)*(short *)((int)param_1 + 6);
    if (iVar3 <= *(short *)((int)param_1 + 6) - param_2) {
      iVar2 = iVar3 + param_2;
    }
    bVar1 = (bool)hasExclusiveAccess(param_1);
  } while (!bVar1);
  *param_1 = iVar2;
  if ((iVar3 < 1) || (0 < (short)param_1[1])) {
    nn::svc::ArbitrateAddress(*DAT_00102d78,param_1,0,param_2,0,0);
  }
  return iVar3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
