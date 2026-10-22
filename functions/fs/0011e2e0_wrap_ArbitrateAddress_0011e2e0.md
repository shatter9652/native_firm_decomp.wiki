# `wrap_ArbitrateAddress_0011e2e0`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011e2e0` |
| Size | `0x38` bytes |
| Kind | wrapper (single call) |
| Source | [`0011e2e0_wrap_ArbitrateAddress_0011e2e0.c`](../../../src/fs/c/0011e2e0_wrap_ArbitrateAddress_0011e2e0.c) |

## Signature

```c
void wrap_ArbitrateAddress_0011e2e0(int param_1);
```

## Callers

- `0012ef00 FUN_0012ef00`
- `00131f98 FUN_00131f98`
- `0011aa12 wrap_ArbitrateAddress_0011e2e0_0011aa12`
- `00118134 FUN_00118134`
- `00114720 FUN_00114720`
- `001251f0 FUN_001251f0`
- `0012ed14 FUN_0012ed14`
- `00110734 FUN_00110734`
- `00122ad0 ref_fs_USER`
- `00131d68 FUN_00131d68`
- `001329e4 FUN_001329e4`
- `001238b0 FUN_001238b0`
- `001074f8 wrap_ArbitrateAddress_0011e2e0_001074f8`
- `0011dc80 wrap_ArbitrateAddress_0011e2e0_0011dc80`
- `00113d0c FUN_00113d0c`
- `00130d00 FUN_00130d00`
- `00113fb0 FUN_00113fb0`
- `00133f28 FUN_00133f28`
- `001323f0 FUN_001323f0`
- `001237bc FUN_001237bc`
- `00117564 FUN_00117564`
- `0011de44 FUN_0011de44`
- `0012dfd0 FUN_0012dfd0`
- `0011be7c wrap_ArbitrateAddress_0011e2e0_0011be7c`
- `00133ee8 FUN_00133ee8`
- `0011e32c FUN_0011e32c`
- `00133f8c FUN_00133f8c`
- `00119ecc wrap_ArbitrateAddress_0011e2e0_00119ecc`
- `00119f5c wrap_ArbitrateAddress_0011e2e0_00119f5c`
- `00133010 FUN_00133010`
- `00132c28 FUN_00132c28`
- `0011e148 FUN_0011e148`
- `00124374 FUN_00124374`
- `001139cc FUN_001139cc`
- `00113728 FUN_00113728`
- `00114d10 FUN_00114d10`
- `00133a9c FUN_00133a9c`
- `0013398c FUN_0013398c`
- `00133230 FUN_00133230`
- `001144f8 FUN_001144f8`
- `001276cc FUN_001276cc`
- `001190b0 FUN_001190b0`
- `00133bd0 FUN_00133bd0`
- `0012e9c0 FUN_0012e9c0`
- `00133f4c FUN_00133f4c`
- `00132c90 FUN_00132c90`
- `001235d8 FUN_001235d8`
- `00131e38 FUN_00131e38`
- `00131054 FUN_00131054`
- `00133c38 FUN_00133c38`
- `001045a8 wrap_ArbitrateAddress_0011e2e0_001045a8`
- `0012df20 FUN_0012df20`
- `00132288 FUN_00132288`
- `00123f80 FUN_00123f80`
- `0012e2f8 FUN_0012e2f8`
- `0011b7f2 wrap_ArbitrateAddress_0011e2e0_0011b7f2`
- `00132f40 FUN_00132f40`
- `001152ac FUN_001152ac`
- `0012ea28 FUN_0012ea28`
- `0012eac0 FUN_0012eac0`
- `0012ee78 FUN_0012ee78`
- `0011dae6 FUN_0011dae6`
- `0012eb4c FUN_0012eb4c`
- `00132068 FUN_00132068`
- `001004d2 FUN_001004d2`
- `00133398 FUN_00133398`
- `00132af4 FUN_00132af4`

## Callees

- `00124dc8 wrap_ArbitrateAddress_00124dc8`

## Decompiled body

```c
void wrap_ArbitrateAddress_0011e2e0(int param_1)

{
  int iVar1;
  undefined4 uVar2;
  
  iVar1 = coproc_movefrom_User_R_Thread_and_Process_ID();
  if (iVar1 != *(int *)(param_1 + 4)) {
    wrap_ArbitrateAddress_00124dc8(param_1);
    uVar2 = coproc_movefrom_User_R_Thread_and_Process_ID();
    *(undefined4 *)(param_1 + 4) = uVar2;
  }
  *(int *)(param_1 + 8) = *(int *)(param_1 + 8) + 1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
