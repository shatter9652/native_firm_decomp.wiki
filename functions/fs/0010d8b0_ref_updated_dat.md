# `ref_updated_dat`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0010d8b0` |
| Size | `0x140` bytes |
| Kind | regular |
| Source | [`0010d8b0_ref_updated_dat.c`](../../../src/fs/c/0010d8b0_ref_updated_dat.c) |

## Signature

```c
int ref_updated_dat(undefined4 *param_1,undefined1 *param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5,undefined4 param_6);
```

## Callers

- `00129434 FUN_00129434`

## Callees

- `0011931e FUN_0011931e`
- `0011dfec FUN_0011dfec`
- `0011b11c FUN_0011b11c`
- `00119070 FUN_00119070`
- `00118fee FUN_00118fee`
- `00119300 FUN_00119300`
- `00119014 FUN_00119014`
- `0011ae78 FUN_0011ae78`
- `00119000 FUN_00119000`
- `0011e32c FUN_0011e32c`
- `00119818 FUN_00119818`
- `001195ba FUN_001195ba`
- `0011dfb8 FUN_0011dfb8`
- `001195c4 FUN_001195c4`
- `0011df04 FUN_0011df04`

## Referenced strings

```
0013416c "/updated.dat"
```

## Referenced data

- `0010d9f0 undefined4`
- `0010d9f4 undefined4`
- `0010d9f8 undefined4`
- `0010d9fc undefined4`

## Decompiled body

```c
int ref_updated_dat(undefined4 *param_1,undefined1 *param_2,undefined4 param_3,undefined4 param_4,
                   undefined4 param_5,undefined4 param_6)

{
  int iVar1;
  undefined4 *puVar2;
  undefined1 auStack_b0 [12];
  int *local_a4;
  int *local_a0;
  undefined4 local_9c;
  undefined4 local_98;
  int local_94;
  undefined4 local_90;
  undefined4 uStack_8c;
  undefined4 uStack_88;
  int *local_84;
  undefined4 local_80;
  undefined4 local_7c;
  undefined4 uStack_78;
  undefined4 uStack_74;
  undefined4 local_70;
  undefined4 uStack_6c;
  undefined4 uStack_68;
  undefined4 local_64;
  undefined1 auStack_60 [24];
  undefined1 auStack_48 [16];
  undefined1 auStack_38 [12];
  undefined4 local_2c;
  undefined4 local_28;
  undefined4 *puStack_24;
  undefined1 *puStack_20;
  undefined4 local_1c;
  undefined4 uStack_18;
  
  *param_2 = 0;
  uStack_88 = *param_1;
  local_28 = 0;
  local_2c = 0;
  local_90 = 0;
  uStack_8c = 0;
  puStack_24 = param_1;
  puStack_20 = param_2;
  local_1c = param_3;
  uStack_18 = param_4;
  FUN_0011931e(auStack_48,param_3,param_5,param_6);
  FUN_001195c4(&local_70,auStack_48);
  local_7c = local_70;
  uStack_78 = uStack_6c;
  uStack_74 = uStack_68;
  iVar1 = FUN_0011e32c(param_1[1],&local_90,DAT_0010d9f0,&local_7c);
  if (iVar1 < 0) {
LAB_0010d8fa:
    FUN_00119818(&local_90);
  }
  else {
    puVar2 = (undefined4 *)FUN_001195ba(&local_2c,&local_90);
    FUN_0011dfec(auStack_b0,*param_1,*puVar2,puVar2[1],0,0);
    iVar1 = DAT_0010d9f4;
    if (local_a4 != (int *)0x0) {
      local_7c = 1;
      FUN_0011df04(auStack_60,&local_7c,0x14);
      FUN_00119300(auStack_38,auStack_60);
      local_80 = 0;
      local_84 = local_a4;
      iVar1 = (**(code **)(*local_a4 + 0xc))(local_a4,&local_80,0,auStack_38,1,0);
      if (iVar1 < 0) {
LAB_0010d956:
        FUN_0011ae78(&local_84);
        FUN_0011dfb8(auStack_b0);
        goto LAB_0010d8fa;
      }
      iVar1 = FUN_0011b11c(0xcd0);
      local_a0 = (int *)0x0;
      if (iVar1 != 0) {
        local_a0 = (int *)FUN_00119070();
      }
      iVar1 = DAT_0010d9f8;
      if (local_a0 != (int *)0x0) {
        iVar1 = FUN_00119014(local_a0,local_1c,local_a4,local_80,0);
        if (iVar1 < 0) {
          FUN_00119000(&local_a0);
          goto LAB_0010d956;
        }
        local_80 = 0;
        local_9c = 4;
        local_98 = DAT_0010d9fc;
        iVar1 = FUN_00118fee();
        local_94 = (iVar1 + 1) * 2;
        iVar1 = (**(code **)(*local_a0 + 0xc))(local_a0,&local_64,0,&local_9c,1,0);
        if (-1 < iVar1) {
          *param_2 = 1;
          (**(code **)(*local_a0 + 0x10))(local_a0,local_64);
        }
        iVar1 = 0;
      }
      FUN_00119000(&local_a0);
      FUN_0011ae78(&local_84);
    }
    FUN_0011dfb8(auStack_b0);
    FUN_00119818(&local_90);
  }
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
