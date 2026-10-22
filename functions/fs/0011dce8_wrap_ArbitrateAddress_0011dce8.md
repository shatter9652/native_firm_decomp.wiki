# `wrap_ArbitrateAddress_0011dce8`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011dce8` |
| Size | `0x70` bytes |
| Kind | wrapper (single call) |
| Source | [`0011dce8_wrap_ArbitrateAddress_0011dce8.c`](../../../src/fs/c/0011dce8_wrap_ArbitrateAddress_0011dce8.c) |

## Signature

```c
void wrap_ArbitrateAddress_0011dce8(int *param_1);
```

## Callers

- `0012ef00 FUN_0012ef00`
- `00131f98 FUN_00131f98`
- `00114720 FUN_00114720`
- `001251f0 FUN_001251f0`
- `0012ed14 FUN_0012ed14`
- `00122ad0 ref_fs_USER`
- `00131d68 FUN_00131d68`
- `001329e4 FUN_001329e4`
- `001238b0 FUN_001238b0`
- `00113d0c FUN_00113d0c`
- `00113fb0 FUN_00113fb0`
- `00133f28 FUN_00133f28`
- `00130d00 FUN_00130d00`
- `001323f0 FUN_001323f0`
- `001237bc FUN_001237bc`
- `0012dfd0 FUN_0012dfd0`
- `00133ee8 FUN_00133ee8`
- `00133f8c FUN_00133f8c`
- `00133010 FUN_00133010`
- `00132c28 FUN_00132c28`
- `00124374 FUN_00124374`
- `001139cc FUN_001139cc`
- `001160b0 wrap_ArbitrateAddress_001160b0`
- `00119eba wrap_ArbitrateAddress_00119eba`
- `0011b0a0 wrap_ArbitrateAddress_0011b0a0`
- `00113728 FUN_00113728`
- `00114d10 FUN_00114d10`
- `00133a9c FUN_00133a9c`
- `0013398c FUN_0013398c`
- `00133230 FUN_00133230`
- `001144f8 FUN_001144f8`
- `001276cc FUN_001276cc`
- `00133bd0 FUN_00133bd0`
- `0012e9c0 FUN_0012e9c0`
- `00133f4c FUN_00133f4c`
- `00132c90 FUN_00132c90`
- `0011bae4 wrap_ArbitrateAddress_0011bae4`
- `0011e298 wrap_ArbitrateAddress_0011dce8_0011e298`
- `001235d8 FUN_001235d8`
- `00131e38 FUN_00131e38`
- `00131054 FUN_00131054`
- `00133c38 FUN_00133c38`
- `0012df20 FUN_0012df20`
- `00132288 FUN_00132288`
- `00123f80 FUN_00123f80`
- `0012e2f8 FUN_0012e2f8`
- `0011aa00 wrap_ArbitrateAddress_0011aa00`
- `00132f40 FUN_00132f40`
- `001152ac FUN_001152ac`
- `0012ea28 FUN_0012ea28`
- `0012eac0 FUN_0012eac0`
- `0012ee78 FUN_0012ee78`
- `0012eb4c FUN_0012eb4c`
- `00132068 FUN_00132068`
- `00133398 FUN_00133398`
- `00132af4 FUN_00132af4`

## Callees

- `0011daa0 ArbitrateAddress`

## Referenced data

- `001249d0 undefined4`
- `00136090 undefined4`

## Decompiled body

```c
void wrap_ArbitrateAddress_0011dce8(int *param_1)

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
    nn::svc::ArbitrateAddress(*DAT_001249d0,param_1,0,1,0,0);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
