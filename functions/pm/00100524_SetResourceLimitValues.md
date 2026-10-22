# `SetResourceLimitValues`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00100524` |
| Size | `0x44c` bytes |
| Kind | regular |
| Source | [`00100524_SetResourceLimitValues.c`](../../../src/pm/c/00100524_SetResourceLimitValues.c) |

## Signature

```c
undefined4 nn::svc::SetResourceLimitValues(undefined4 *param_1);
```

## Callers

- `00100084 ref_pm_app`

## Callees

- `00103658 wrap_ArbitrateAddress_00103658`
- `001036e0 FUN_001036e0`
- `00100e6c OpenProcess`
- `00103604 FUN_00103604`
- `00100fb4 wrap_CreateThread`
- `00100e20 CreateEvent`
- `001036c4 FUN_001036c4`
- `00101318 FUN_00101318`
- `00100e50 GetSystemInfo`
- `0010352c FUN_0010352c`
- `001035e4 FUN_001035e4`
- `00100e38 CreateResourceLimit`
- `00101bb4 FUN_00101bb4`
- `00103710 FUN_00103710`
- `00103780 FUN_00103780`
- `00100f44 FUN_00100f44`
- `00103690 FUN_00103690`
- `00101134 ref_Loader`

## Supervisor calls

- `svc 0x79`
- `svc 0x77`
- `svc 0x7c`

## Referenced strings

```
00106058 "fs:REG"
```

## Referenced data

- `00100970 undefined4`
- `00100974 undefined4`
- `00107008 undefined4`
- `00100978 undefined4`
- `00106048 undefined4`
- `0010097c undefined4`
- `00100980 undefined4`
- `00107010 undefined4`
- `00107014 undefined4`
- `001070b0 undefined4`
- `001070b4 undefined4`
- `00107100 undefined4`
- `00107104 undefined4`
- `00107060 undefined4`
- `00107064 undefined4`
- `00100984 undefined4`
- `00100988 undefined4`
- `0010098c undefined4`
- `00100998 undefined4`
- `00100994 undefined4`
- `0010099c undefined4`
- `00100990 undefined4`
- `001009a0 undefined4`
- `001009a4 undefined4`
- `0010a388 undefined4`
- `001060a0 undefined4`
- `001060a4 undefined4`
- `0010a38c undefined4`
- `0010a390 undefined4`
- `001009ac undefined4`
- `001009b0 undefined4`
- ...

## Decompiled body

```c
undefined4 nn::svc::SetResourceLimitValues(undefined4 *param_1)

{
  bool bVar1;
  undefined4 *puVar2;
  undefined4 *puVar3;
  int iVar4;
  int iVar5;
  uint uVar6;
  undefined4 uVar7;
  int *piVar8;
  undefined4 extraout_r1;
  int extraout_r1_00;
  int *piVar9;
  int iVar10;
  undefined4 uVar11;
  undefined4 *local_50;
  undefined4 local_4c;
  uint local_48;
  int local_44;
  undefined4 local_40;
  undefined4 *local_3c;
  undefined4 local_38;
  undefined4 local_34;
  undefined4 local_30;
  undefined4 local_2c;
  
  iVar5 = DAT_00100974;
  piVar8 = DAT_00100970;
  local_50 = (undefined4 *)0x0;
  iVar4 = DAT_00100974;
  if ((*DAT_00100970 == 0) && (iVar4 = CreateEvent(&local_50), -1 < iVar4)) {
    *piVar8 = (int)local_50;
    iVar4 = 0;
  }
  if (iVar4 < 0) {
    FUN_00103710();
  }
  local_50 = (undefined4 *)0x0;
  if ((param_1[0xc] == 0) && (iVar5 = CreateEvent(&local_50,0), -1 < iVar5)) {
    iVar5 = 0;
    param_1[0xc] = local_50;
  }
  if (iVar5 < 0) {
    FUN_00103710();
  }
  puVar2 = DAT_00100978;
  *param_1 = 0;
  *(undefined1 *)(param_1 + 0xd) = 0;
  *(undefined1 *)((int)param_1 + 0x35) = 0;
  puVar3 = DAT_00100980;
  iVar5 = DAT_0010097c;
  param_1[0xe] = *puVar2;
  *(undefined1 *)((int)param_1 + 0x36) = 0;
  *(undefined1 *)((int)param_1 + 0x37) = 0;
  uVar6 = *(uint *)(iVar5 + 0x44);
  *puVar3 = *(undefined4 *)(iVar5 + 0x40);
  puVar3[1] = 0;
  if (uVar6 < 0x1200000) {
    puVar3[0x28] = 0;
    puVar3[0x29] = 0;
    puVar3[0x3c] = 0x1680000;
    puVar3[0x3d] = 0;
    puVar3[0x14] = uVar6 - 0x600000;
    puVar3[0x15] = 0;
  }
  else if (uVar6 < 0x2c00000) {
    puVar3[0x28] = 0x600000;
    puVar3[0x29] = 0;
    puVar3[0x3c] = 0x1680000;
    puVar3[0x3d] = 0;
    puVar3[0x14] = uVar6 - 0x600000;
    puVar3[0x15] = 0;
  }
  else {
    uVar6 = uVar6 + 0xfd400000 >> 2;
    puVar3[0x15] = 0;
    puVar3[0x14] = uVar6 * 3 + 0x2600000;
    puVar3[0x3c] = uVar6 + 0x1680000;
    puVar3[0x3d] = 0;
    puVar3[0x28] = uVar6 + 0x600000;
    puVar3[0x29] = 0;
  }
  FUN_00101318(param_1 + 0x620,0x900);
  local_4c = 0;
  local_50 = (undefined4 *)0x4;
  FUN_00101bb4(param_1 + 0xf,0x400,param_1 + 0x20,0x1800);
  iVar5 = FUN_001036e0(param_1[0x17],param_1[0x15]);
  do {
    bVar1 = (bool)hasExclusiveAccess(param_1 + 0x1b);
  } while (!bVar1);
  param_1[0x1b] = iVar5 - param_1[0x1a];
  do {
    bVar1 = (bool)hasExclusiveAccess(param_1 + 0x1c);
  } while (!bVar1);
  *(undefined2 *)(param_1 + 0x1c) = 0;
  *(short *)((int)param_1 + 0x72) = (short)(iVar5 - param_1[0x1a]);
  FUN_001036c4(param_1 + 0x1d);
  iVar5 = 0;
  uVar7 = extraout_r1;
  do {
    CreateResourceLimit(param_1 + iVar5 + 8,uVar7);
    iVar4 = iVar5 + 8;
    iVar10 = iVar5 * 0x14;
    software_interrupt(SetResourceLimitValues);
    iVar5 = iVar5 + 1;
    uVar7 = DAT_00100984;
  } while (iVar5 < 4);
  ref_Loader(param_1[iVar4],DAT_00100984,puVar3 + iVar10,10);
  local_40 = 0;
  uVar7 = FUN_00103780(DAT_00100988);
  FUN_00103690(&local_40,DAT_00100988,uVar7,0);
  if (param_1 + 1 != (undefined4 *)0x0) {
    param_1[1] = local_40;
  }
  GetSystemInfo(&local_48,0x1a,0);
  wrap_ArbitrateAddress_00103658(param_1 + 3);
  iVar4 = DAT_0010098c;
  uVar6 = 0;
  iVar5 = -local_48;
  iVar10 = extraout_r1_00;
  if ((int)-(local_44 + (uint)(local_48 != 0)) < 0 !=
      (SBORROW4(0,local_44) != SBORROW4(-local_44,(uint)(local_48 != 0)))) {
    do {
      local_50 = (undefined4 *)0x0;
      iVar5 = OpenProcess(&local_50,uVar6,iVar5);
      if (-1 < iVar5) {
        piVar8 = (int *)FUN_00103604(0x24);
        if (piVar8 != (int *)0x0) {
          *piVar8 = 0;
          piVar8[1] = 0;
          piVar8[2] = (int)local_50;
          piVar8[3] = uVar6;
          piVar8[4] = 0x1000;
          piVar8[5] = iVar4;
          piVar8[6] = 0;
          piVar8[7] = 0;
          *(undefined2 *)(piVar8 + 8) = 2;
          *(undefined1 *)((int)piVar8 + 0x22) = 0;
          *(undefined1 *)((int)piVar8 + 0x23) = 1;
        }
        piVar9 = (int *)param_1[2];
        if (piVar9 == (int *)0x0) {
          piVar8[1] = (int)piVar8;
          *piVar8 = (int)piVar8;
          param_1[2] = piVar8;
        }
        else {
          piVar8[1] = (int)piVar9;
          *(int **)(*piVar9 + 4) = piVar8;
          *piVar8 = *piVar9;
          *piVar9 = (int)piVar8;
        }
        software_interrupt(SetProcessResourceLimits);
      }
      uVar6 = uVar6 + 1;
      iVar10 = uVar6 - local_48;
      iVar5 = local_44;
    } while ((int)-(local_44 + (uint)(uVar6 < local_48)) < 0 !=
             (SBORROW4(0,local_44) != SBORROW4(-local_44,(uint)(uVar6 < local_48))));
  }
  FUN_001035e4(param_1 + 3,iVar10);
  uVar7 = DAT_00100994;
  software_interrupt(KernelSetState);
  local_34 = DAT_00100998;
  local_30 = DAT_0010099c;
  local_2c = DAT_001009a0;
  local_50 = param_1 + 0xa60;
  local_4c = DAT_00100994;
  local_48 = 0xfffffffe;
  local_44 = 0;
  local_38 = 4;
  local_3c = param_1;
  iVar5 = wrap_CreateThread(param_1 + 6,&local_38,DAT_00100990,&local_3c);
  if (iVar5 < 0) {
    FUN_00103710();
  }
  puVar3 = DAT_001009a4;
  DAT_001009a4[2] = param_1;
  uVar11 = puVar2[0x17];
  puVar3[3] = puVar2[0x16];
  puVar3[4] = uVar11;
  FUN_00100f44(puVar3 + 5,0);
  FUN_00100f44(puVar3 + 7,0);
  FUN_0010352c(puVar3 + 5);
  local_3c = puVar3;
  local_34 = DAT_001009ac;
  local_38 = 4;
  local_30 = DAT_001009b0;
  local_2c = DAT_001009b4;
  local_50 = param_1 + 0xc60;
  local_4c = uVar7;
  local_48 = 0xfffffffe;
  local_44 = 0;
  iVar5 = wrap_CreateThread(puVar3,&local_38,DAT_001009a8,&local_3c);
  if (iVar5 < 0) {
    FUN_00103710();
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
