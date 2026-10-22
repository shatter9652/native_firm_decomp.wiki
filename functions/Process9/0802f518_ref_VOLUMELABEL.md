# `ref_VOLUMELABEL`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802f518` |
| Size | `0xa6` bytes |
| Kind | regular |
| Source | [`0802f518_ref_VOLUMELABEL.c`](../../../src/Process9/c/0802f518_ref_VOLUMELABEL.c) |

## Signature

```c
undefined4 ref_VOLUMELABEL(byte *param_1,int param_2);
```

## Callers

- `0802d2f0 FUN_0802d2f0`

## Callees

- `08058e30 FUN_08058e30`
- `080614dc FUN_080614dc`
- `080609c8 FUN_080609c8`
- `0803151c FUN_0803151c`
- `0806190c FUN_0806190c`
- `0803159c FUN_0803159c`
- `0806110e thunk_FUN_0806110e`
- `08061940 FUN_08061940`
- `08056e3e FUN_08056e3e`
- `0803120c FUN_0803120c`

## Referenced strings

```
0809351c "MSWIN4.1"
08093525 "VOLUMELABEL"
```

## Referenced data

- `0802f5c0 undefined4`
- `08095278 undefined4`
- `0802f5c4 undefined4`
- `08095560 undefined4`
- `0802f5c8 undefined4`
- `0802f5cc undefined4`
- `08095564 undefined4`

## Decompiled body

```c
undefined4 ref_VOLUMELABEL(byte *param_1,int param_2)

{
  uint uVar1;
  int iVar2;
  int iVar3;
  undefined4 uVar4;
  uint extraout_r3;
  char acStack_c0 [26];
  undefined1 local_a6;
  undefined1 local_98;
  undefined4 local_94;
  char acStack_90 [24];
  undefined4 local_78;
  undefined4 auStack_74 [5];
  int local_60;
  
  if (*DAT_0802f5c0 != 0) {
    FUN_08061940();
    uVar1 = FUN_08056e3e(param_1,param_2);
    if ((((int)uVar1 < 0) || (iVar2 = FUN_080614dc(uVar1), iVar2 == 0)) ||
       ((*(uint *)(iVar2 + 0x2f0) & 1) == 0)) {
      uVar4 = 10;
    }
    else {
      FUN_08058e30(uVar1);
      iVar3 = FUN_0803120c(iVar2,auStack_74);
      if (iVar3 != 0) {
        thunk_FUN_0806110e(acStack_c0,0,0x4c);
        FUN_080609c8(acStack_c0,(char *)*DAT_0802f5c4,0);
        local_98 = (undefined1)uVar1;
        local_a6 = 0xf8;
        local_94 = DAT_0802f5c8;
        FUN_080609c8(acStack_90,(char *)*DAT_0802f5cc,0);
        local_78 = 0x200;
        if (local_60 != 0) {
          uVar4 = FUN_0803159c(iVar2,(int)auStack_74,acStack_c0,extraout_r3);
          return uVar4;
        }
        uVar4 = FUN_0803151c(iVar2,(int)auStack_74,acStack_c0,extraout_r3);
        return uVar4;
      }
      uVar4 = 0x33;
    }
    FUN_0806190c(uVar4);
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
