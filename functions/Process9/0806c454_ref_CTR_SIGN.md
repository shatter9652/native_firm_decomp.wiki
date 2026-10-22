# `ref_CTR_SIGN`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0806c454` |
| Size | `0x44` bytes |
| Kind | regular |
| Source | [`0806c454_ref_CTR_SIGN.c`](../../../src/Process9/c/0806c454_ref_CTR_SIGN.c) |

## Signature

```c
void ref_CTR_SIGN(int param_1,uint *param_2,uint *param_3,uint param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `08060870 FUN_08060870`
- `08060878 FUN_08060878`
- `08060824 FUN_08060824`

## Referenced strings

```
0809350c "CTR-SIGN"
```

## Referenced data

- `0806c498 undefined4`
- `0806c49c undefined4`
- `08095348 undefined4`

## Decompiled body

```c
void ref_CTR_SIGN(int param_1,uint *param_2,uint *param_3,uint param_4)

{
  uint extraout_r2;
  uint extraout_r3;
  uint extraout_r3_00;
  uint extraout_r3_01;
  undefined4 extraout_r3_02;
  int local_88 [29];
  
  local_88[0] = DAT_0806c498;
  FUN_08060824((int)local_88);
  FUN_08060870(local_88,*(uint **)(DAT_0806c49c + 0x2c),8,extraout_r3);
  FUN_08060870(local_88,(uint *)(param_1 + 0x10),8,extraout_r3_00);
  FUN_08060870(local_88,param_3,param_4,extraout_r3_01);
  FUN_08060878(local_88,param_2,extraout_r2,extraout_r3_02);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
