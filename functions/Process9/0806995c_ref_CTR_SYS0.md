# `ref_CTR_SYS0`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0806995c` |
| Size | `0x4a` bytes |
| Kind | regular |
| Source | [`0806995c_ref_CTR_SYS0.c`](../../../src/Process9/c/0806995c_ref_CTR_SYS0.c) |

## Signature

```c
void ref_CTR_SYS0(int param_1,uint *param_2,uint *param_3,uint param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `08060870 FUN_08060870`
- `08060878 FUN_08060878`
- `08060824 FUN_08060824`

## Referenced strings

```
080934e8 "CTR-SYS0"
```

## Referenced data

- `080699a8 undefined4`
- `080699ac undefined4`
- `08095228 undefined4`

## Decompiled body

```c
void ref_CTR_SYS0(int param_1,uint *param_2,uint *param_3,uint param_4)

{
  uint extraout_r2;
  uint extraout_r3;
  uint extraout_r3_00;
  uint extraout_r3_01;
  undefined4 extraout_r3_02;
  int local_90 [28];
  uint local_20;
  undefined4 local_1c;
  
  local_90[0] = DAT_080699a8;
  FUN_08060824((int)local_90);
  FUN_08060870(local_90,(uint *)*DAT_080699ac,8,extraout_r3);
  local_1c = *(undefined4 *)(param_1 + 0x10);
  local_20 = *(uint *)(param_1 + 0xc);
  FUN_08060870(local_90,&local_20,8,extraout_r3_00);
  FUN_08060870(local_90,param_3,param_4,extraout_r3_01);
  FUN_08060878(local_90,param_2,extraout_r2,extraout_r3_02);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
