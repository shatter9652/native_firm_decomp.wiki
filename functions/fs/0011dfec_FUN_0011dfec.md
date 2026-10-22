# `FUN_0011dfec`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011dfec` |
| Size | `0x34` bytes |
| Kind | wrapper (single call) |
| Source | [`0011dfec_FUN_0011dfec.c`](../../../src/fs/c/0011dfec_FUN_0011dfec.c) |

## Signature

```c
int * FUN_0011dfec(int *param_1,int param_2,int param_3,int param_4,undefined4 param_5,undefined4 param_6);
```

## Callers

- `001220fe FUN_001220fe`
- `0010c364 FUN_0010c364`
- `00118134 FUN_00118134`
- `00117e4e FUN_00117e4e`
- `0010bf60 FUN_0010bf60`
- `0010bddc FUN_0010bddc`
- `00118ed0 FUN_00118ed0`
- `0010d8b0 ref_updated_dat`
- `0010f85c FUN_0010f85c`
- `0010c24c FUN_0010c24c`
- `0010be28 FUN_0010be28`
- `00117e34 FUN_00117e34`
- `0010f3f4 FUN_0010f3f4`
- `0010c16c FUN_0010c16c`
- `0010038a FUN_0010038a`
- `001221b8 FUN_001221b8`
- `0010c758 FUN_0010c758`
- `0010e294 FUN_0010e294`
- `001178b4 FUN_001178b4`
- `0010c078 FUN_0010c078`
- `0010e1c8 FUN_0010e1c8`
- `0011853c FUN_0011853c`
- `0010d7e0 FUN_0010d7e0`
- `0010bff4 FUN_0010bff4`
- `0010da2c FUN_0010da2c`
- `0010be68 FUN_0010be68`
- `00119374 FUN_00119374`
- `0010c038 FUN_0010c038`
- `001179e8 FUN_001179e8`
- `0010ddb4 FUN_0010ddb4`
- `0010fc98 FUN_0010fc98`
- `0010d708 FUN_0010d708`
- `00117bbc FUN_00117bbc`
- `0010d604 FUN_0010d604`
- `0011921c FUN_0011921c`
- `0010e420 FUN_0010e420`
- `001002d0 FUN_001002d0`
- `0010def8 FUN_0010def8`
- `001220f0 FUN_001220f0`

## Callees

- `00119d78 FUN_00119d78`

## Referenced data

- `0011e020 undefined4`
- `0013412c undefined4`
- `00134128 undefined4`

## Decompiled body

```c
int * FUN_0011dfec(int *param_1,int param_2,int param_3,int param_4,undefined4 param_5,
                  undefined4 param_6)

{
  int *piVar1;
  int iVar2;
  int *piVar3;
  
  *param_1 = param_2;
  param_1[1] = param_3;
  param_1[2] = param_4;
  piVar1 = (int *)((DAT_0011e020[1] >> 1) + param_2);
  piVar3 = DAT_0011e020;
  if ((DAT_0011e020[1] & 1U) != 0) {
    piVar3 = (int *)(*piVar1 + *DAT_0011e020);
  }
  iVar2 = (*(code *)*piVar3)(piVar1,param_3,param_4,param_6,param_5);
  param_1[3] = iVar2;
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
