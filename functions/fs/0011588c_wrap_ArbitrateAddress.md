# `wrap_ArbitrateAddress`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011588c` |
| Size | `0x74` bytes |
| Kind | wrapper (single call) |
| Source | [`0011588c_wrap_ArbitrateAddress.c`](../../../src/fs/c/0011588c_wrap_ArbitrateAddress.c) |

## Signature

```c
int wrap_ArbitrateAddress(int *param_1,int param_2);
```

## Callers

- `001238b0 FUN_001238b0`
- `001251f0 FUN_001251f0`
- `00131e38 FUN_00131e38`

## Callees

- `0011daa0 ArbitrateAddress`

## Referenced data

- `00115900 undefined4`
- `00136090 undefined4`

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
    nn::svc::ArbitrateAddress(*DAT_00115900,param_1,0,param_2,0,0);
  }
  return iVar3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
