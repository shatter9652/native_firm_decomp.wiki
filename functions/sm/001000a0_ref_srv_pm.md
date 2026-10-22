# `ref_srv_pm`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `001000a0` |
| Size | `0x830` bytes |
| Kind | regular |
| Source | [`001000a0_ref_srv_pm.c`](../../../src/sm/c/001000a0_ref_srv_pm.c) |

## Signature

```c
void ref_srv_pm(void);
```

## Callers

- `00100000 ctr_entry`

## Callees

- `001009a4 AcceptSession`
- `00102458 FUN_00102458`
- `001009e0 FUN_001009e0`
- `001009bc ReplyAndReceive`
- `00102250 FUN_00102250`
- `00100ba4 FUN_00100ba4`
- `00100d64 FUN_00100d64`
- `00100c64 FUN_00100c64`
- `00100d34 FUN_00100d34`
- `00100afc FUN_00100afc`
- `0010241c GetProcessId`
- `00102434 CreatePort`
- `00100d10 FUN_00100d10`
- `001024ac FUN_001024ac`
- `00102280 FUN_00102280`

## Supervisor calls

- `svc 0x23`

## Referenced strings

```
0010500d "srv:pm"
```

## Referenced data

- `001008d8 undefined4`
- `001008d4 undefined4`
- `001008dc undefined4`
- `001008e0 undefined4`
- `001008d0 undefined4`
- `001008e4 undefined4`
- `00109f68 undefined2`
- `00106004 undefined4`
- `001008e8 undefined4`
- `001008ec undefined4`
- `00109d30 undefined4`
- `00109d34 undefined4`
- `00105004 undefined4`
- `001099b0 undefined4`
- `001099b4 undefined4`
- `001008f0 undefined4`
- `00106050 undefined4`
- `001008f4 undefined4`
- `00106c80 undefined4`
- `001008f8 undefined4`
- `00106008 undefined4`
- `001008fc undefined4`
- `001099a8 undefined4`
- `00105000 undefined4`
- `00100900 undefined4`
- `00100908 undefined4`
- `0010090c undefined4`
- `001099ac undefined4`
- `00100904 undefined4`
- `00106c9c undefined4`
- `001099a4 undefined4`
- ...

## Decompiled body

```c
void ref_srv_pm(void)

{
  undefined4 *puVar1;
  undefined4 *puVar2;
  int iVar3;
  undefined4 uVar4;
  int iVar5;
  int iVar6;
  undefined4 *puVar7;
  int iVar8;
  undefined4 uVar9;
  int iVar10;
  undefined4 uVar11;
  int iVar12;
  undefined4 uVar13;
  int *piVar14;
  undefined4 *puVar15;
  uint uVar16;
  undefined4 uVar17;
  undefined4 local_50;
  undefined4 local_4c;
  undefined4 local_48 [2];
  int local_40;
  int iStack_3c;
  int iStack_38;
  int iStack_34;
  undefined4 uStack_30;
  undefined4 uStack_2c;
  int iStack_28;
  int iStack_24;
  int local_20;
  int local_1c;
  undefined4 local_18 [2];
  char local_10 [4];
  int local_c [3];
  
  iStack_24 = DAT_001008d8 + 0xff00;
  local_20 = DAT_001008dc + 0xff0000;
  local_40 = DAT_001008d4;
  iStack_3c = DAT_001008d8;
  local_1c = DAT_001008e0 + -0x1000000;
  iStack_28 = DAT_001008d4 + 0xff;
  iStack_38 = DAT_001008dc;
  iStack_34 = DAT_001008e0;
  uStack_30 = DAT_001008d0;
  uStack_2c = 0;
  DAT_001008e4[1] = (int)&local_40;
  puVar2 = DAT_001008ec;
  puVar1 = DAT_001008e8;
  iVar3 = 3;
  DAT_001008e8[0xe3] = 3;
  puVar1[0xe4] = 0;
  do {
    puVar7 = puVar1 + iVar3;
    iVar3 = iVar3 + 1;
    *puVar7 = puVar2[1];
  } while (iVar3 < 0xe3);
  FUN_001024ac(DAT_001008f0,0x28,DAT_001008f0 + 0x30,0xc00,8,0);
  iVar3 = FUN_00100afc(DAT_001008f4);
  puVar1 = DAT_001008f8;
  if (-1 < iVar3) {
    iVar3 = 0;
    *DAT_001008f8 = DAT_001008f4;
    FUN_00100d64(puVar1);
  }
  if (iVar3 < 0) {
    FUN_00102458();
  }
  local_50 = 0;
  local_4c = 0;
  iVar3 = nn::svc::CreatePort(&local_50,&local_4c,DAT_001008fc,0x40);
  if (iVar3 < 0) {
    FUN_00102458();
  }
  DAT_001008e8[1] = local_50;
  iVar3 = nn::svc::GetProcessId(local_48,*puVar2);
  if (iVar3 < 0) {
    FUN_00102458();
  }
  uVar4 = FUN_001009e0(DAT_00100900);
  iVar3 = FUN_00102280(DAT_001008f4,&local_50,local_48[0],DAT_00100900,uVar4,0x40);
  if (iVar3 < 0) {
    FUN_00102458();
  }
  iVar3 = DAT_0010090c;
  uVar4 = DAT_00100908;
  puVar1 = DAT_001008e8;
  DAT_001008e8[2] = local_50;
  *puVar1 = *(undefined4 *)(DAT_00100904 + 0x4c);
  iVar10 = puVar2[1];
LAB_0010021c:
  puVar7 = DAT_001008e8;
  if (iVar10 == puVar2[1]) {
    iVar5 = coproc_movefrom_User_R_Thread_and_Process_ID();
    *(undefined4 *)(iVar5 + 0x80) = uVar4;
  }
  iVar6 = nn::svc::ReplyAndReceive(local_c,puVar7,puVar7[0xe3],iVar10);
  iVar12 = local_c[0];
  iVar5 = DAT_001008f0;
  if (iVar6 < 0) {
    iVar12 = local_c[0] + -3;
    if (iVar6 == iVar3) {
      if (local_c[0] < 0) {
        iVar12 = 0;
        if (0 < (int)DAT_001008e8[0xe4]) {
          do {
            if (DAT_001008e8[iVar12 + 3] == iVar10) goto LAB_00100818;
            iVar12 = iVar12 + 1;
          } while (iVar12 < (int)DAT_001008e8[0xe4]);
        }
        iVar12 = -1;
      }
LAB_00100818:
      puVar7 = (undefined4 *)puVar1[iVar12 * 2 + 0xe6];
      if (puVar1[iVar12 * 2 + 0xe5] == 0) {
        *puVar7 = *(undefined4 *)(DAT_001008f0 + 0x24);
        *(undefined4 **)(iVar5 + 0x24) = puVar7;
        *(int *)(iVar5 + 0x2c) = *(int *)(iVar5 + 0x2c) + -1;
      }
      else if (puVar1[iVar12 * 2 + 0xe5] != 1) {
        FUN_00102458();
      }
      puVar7 = DAT_001008e8;
      software_interrupt(CloseHandle);
      iVar5 = DAT_001008e8[0xe3];
      iVar10 = DAT_001008e8[0xe4] + 2;
      if (iVar12 != iVar10) {
        DAT_001008e8[iVar12 + 3] = DAT_001008e8[iVar10];
        uVar9 = puVar7[puVar7[0xe4] * 2 + 0xe4];
        puVar1[iVar12 * 2 + 0xe5] = puVar7[puVar7[0xe4] * 2 + 0xe3];
        puVar1[iVar12 * 2 + 0xe6] = uVar9;
      }
      if (iVar10 != iVar5 + -1) {
        puVar7[iVar10] = puVar7[iVar5 + -1];
      }
      puVar7[0xe3] = puVar7[0xe3] + -1;
      puVar7[0xe4] = puVar7[0xe4] + -1;
    }
    else {
code_r0x0010040c:
      FUN_00102458();
    }
  }
  else {
    iVar10 = puVar1[local_c[0]];
    if (puVar1[0xe4] + 3 <= local_c[0]) {
      iVar5 = FUN_00100ba4(DAT_001008f4,local_10,iVar10);
      puVar7 = DAT_001008e8;
      if (local_10[0] != '\0') {
        iVar6 = DAT_001008e8[0xe3];
        iVar12 = DAT_001008e8[0xe4] + 3;
        if (iVar12 < iVar6) {
          uVar16 = iVar6 - iVar12 & 1;
        }
        else {
          uVar16 = 0;
        }
        iVar8 = iVar12;
        if (iVar12 < (int)(uVar16 + iVar12)) {
          do {
            if (DAT_001008e8[iVar8] == iVar10) goto LAB_00100314;
            iVar8 = iVar8 + 1;
          } while (iVar8 < (int)(uVar16 + iVar12));
        }
        iVar8 = uVar16 + iVar12;
        while( true ) {
          if (iVar6 <= iVar8) goto LAB_00100334;
          if (DAT_001008e8[iVar8] == iVar10) goto LAB_00100314;
          if (DAT_001008e8[iVar8 + 1] == iVar10) break;
          iVar8 = iVar8 + 2;
        }
        iVar8 = iVar8 + 1;
LAB_00100314:
        if (-1 < iVar8) {
          DAT_001008e8[iVar8] = DAT_001008e8[iVar6 + -1];
          puVar7[0xe3] = puVar7[0xe3] + -1;
        }
      }
LAB_00100334:
      iVar10 = coproc_movefrom_User_R_Thread_and_Process_ID();
      uVar9 = *(undefined4 *)(iVar5 + 0x18);
      uVar11 = *(undefined4 *)(iVar5 + 0x1c);
      uVar13 = *(undefined4 *)(iVar5 + 0x20);
      uVar17 = *(undefined4 *)(iVar5 + 0x24);
      *(undefined4 *)(iVar10 + 0x80) = *(undefined4 *)(iVar5 + 0x14);
      *(undefined4 *)(iVar10 + 0x84) = uVar9;
      *(undefined4 *)(iVar10 + 0x88) = uVar11;
      *(undefined4 *)(iVar10 + 0x8c) = uVar13;
      *(undefined4 *)(iVar10 + 0x90) = uVar17;
      iVar10 = *(int *)(iVar5 + 8);
      iVar12 = *(int *)(iVar5 + 0xc);
      uVar9 = *(undefined4 *)(iVar5 + 0x10);
      (**(code **)(DAT_00100910 + iVar12 * 4))(uVar9);
      if (iVar12 != 0) {
        FUN_00102458();
      }
      puVar7 = DAT_001008e8;
      iVar6 = DAT_001008e8[0xe4];
      iVar5 = iVar6 + 3;
      if (iVar5 < (int)DAT_001008e8[0xe3]) {
        DAT_001008e8[DAT_001008e8[0xe3]] = DAT_001008e8[iVar5];
      }
      puVar7[iVar5] = iVar10;
      puVar7[0xe4] = puVar7[0xe4] + 1;
      puVar7[0xe3] = puVar7[0xe3] + 1;
      puVar7[iVar6 * 2 + 0xe5] = iVar12;
      puVar7[iVar6 * 2 + 0xe6] = uVar9;
      goto LAB_0010021c;
    }
    if (local_c[0] < 3) {
      if (local_c[0] < 1) {
        if (local_c[0] < 0) goto LAB_001008a8;
        iVar5 = FUN_00100c64(DAT_001008f4);
        iVar10 = coproc_movefrom_User_R_Thread_and_Process_ID();
        uVar9 = *(undefined4 *)(iVar5 + 0x18);
        uVar11 = *(undefined4 *)(iVar5 + 0x1c);
        uVar13 = *(undefined4 *)(iVar5 + 0x20);
        uVar17 = *(undefined4 *)(iVar5 + 0x24);
        *(undefined4 *)(iVar10 + 0x80) = *(undefined4 *)(iVar5 + 0x14);
        *(undefined4 *)(iVar10 + 0x84) = uVar9;
        *(undefined4 *)(iVar10 + 0x88) = uVar11;
        *(undefined4 *)(iVar10 + 0x8c) = uVar13;
        *(undefined4 *)(iVar10 + 0x90) = uVar17;
        iVar10 = *(int *)(iVar5 + 8);
        iVar12 = *(int *)(iVar5 + 0xc);
        uVar9 = *(undefined4 *)(iVar5 + 0x10);
        (**(code **)(DAT_00100910 + iVar12 * 4))(uVar9);
        if (iVar12 != 0) {
          FUN_00102458();
        }
        puVar7 = DAT_001008e8;
        iVar5 = DAT_001008e8[0xe4];
        iVar6 = iVar5 + 3;
        if (iVar6 < (int)DAT_001008e8[0xe3]) {
          DAT_001008e8[DAT_001008e8[0xe3]] = DAT_001008e8[iVar6];
        }
        puVar7[iVar6] = iVar10;
        puVar7[0xe4] = puVar7[0xe4] + 1;
        puVar7[0xe3] = puVar7[0xe3] + 1;
        puVar7[iVar5 * 2 + 0xe5] = iVar12;
        puVar7[iVar5 * 2 + 0xe6] = uVar9;
      }
      else {
        iVar5 = local_c[0] + -1;
        local_18[0] = 0;
        iVar10 = nn::svc::AcceptSession(local_18,iVar10);
        if (iVar10 < 0) {
          FUN_00102458();
        }
        iVar10 = DAT_001008f0;
        piVar14 = DAT_001008e4;
        puVar7 = (undefined4 *)0x0;
        if (iVar5 == 0) {
          puVar15 = *(undefined4 **)(DAT_001008f0 + 0x24);
          if (puVar15 != (undefined4 *)0x0) {
            *(undefined4 *)(DAT_001008f0 + 0x24) = *puVar15;
            *(int *)(iVar10 + 0x2c) = *(int *)(iVar10 + 0x2c) + 1;
            if ((*(uint *)(iVar10 + 0x14) & 1) != 0) {
              FUN_00102250(puVar15,*(int *)(iVar10 + 0x18) + (int)puVar15,0);
            }
            *puVar15 = DAT_001008f4;
            puVar15[1] = 0xffffffff;
            puVar15[2] = 0;
            puVar7 = puVar15;
          }
        }
        else if (iVar5 == 1) {
          if (0 < *DAT_001008e4) {
            FUN_00102458();
          }
          puVar7 = DAT_001008f8;
          *piVar14 = *piVar14 + 1;
        }
        else {
          FUN_00102458();
        }
        puVar15 = DAT_001008e8;
        iVar12 = DAT_001008e8[0xe4];
        iVar10 = iVar12 + 3;
        if (iVar10 < (int)DAT_001008e8[0xe3]) {
          DAT_001008e8[DAT_001008e8[0xe3]] = DAT_001008e8[iVar10];
        }
        puVar15[iVar10] = local_18[0];
        puVar15[0xe4] = puVar15[0xe4] + 1;
        puVar15[0xe3] = puVar15[0xe3] + 1;
        puVar15[iVar12 * 2 + 0xe5] = iVar5;
        puVar15[iVar12 * 2 + 0xe6] = puVar7;
        iVar10 = puVar2[1];
      }
      goto LAB_0010021c;
    }
    iVar5 = local_c[0] + -3;
    piVar14 = puVar1 + iVar5 * 2 + 0xe5;
    (**(code **)(DAT_00100910 + puVar1[iVar5 * 2 + 0xe5] * 4))(puVar1[iVar5 * 2 + 0xe6]);
    if (*piVar14 != 0) {
      if (*piVar14 != 1) goto code_r0x0010040c;
      goto LAB_0010021c;
    }
    iVar6 = coproc_movefrom_User_R_Thread_and_Process_ID();
    uVar16 = *(uint *)(iVar6 + 0x84);
    if (((uVar16 & 0x3fc00) != 0x6400) || ((uVar16 & 0x7e00000) != 0x400000)) goto LAB_0010021c;
    if (uVar16 == DAT_00100914) {
      iVar6 = puVar1[iVar5 * 2 + 0xe6];
      *(int *)(iVar6 + 8) = iVar10;
      uVar9 = puVar1[iVar5 * 2 + 0xe6];
      *(int *)(iVar6 + 0xc) = *piVar14;
      *(undefined4 *)(iVar6 + 0x10) = uVar9;
      FUN_00100d34(DAT_001008f4,puVar1[iVar5 * 2 + 0xe6]);
      puVar7 = DAT_001008e8;
      iVar6 = DAT_001008e8[0xe3];
      iVar10 = DAT_001008e8[0xe4] + 2;
      if (iVar5 != iVar10) {
        DAT_001008e8[iVar12] = DAT_001008e8[iVar10];
        uVar9 = puVar7[puVar7[0xe4] * 2 + 0xe4];
        puVar1[iVar5 * 2 + 0xe5] = puVar7[puVar7[0xe4] * 2 + 0xe3];
        puVar1[iVar5 * 2 + 0xe6] = uVar9;
      }
      if (iVar10 != iVar6 + -1) {
        puVar7[iVar10] = puVar7[iVar6 + -1];
      }
      puVar7[0xe3] = puVar7[0xe3] + -1;
      puVar7[0xe4] = puVar7[0xe4] + -1;
    }
    else if (uVar16 == DAT_00100918) {
      iVar6 = puVar1[iVar5 * 2 + 0xe6];
      *(int *)(iVar6 + 8) = iVar10;
      uVar9 = puVar1[iVar5 * 2 + 0xe6];
      *(int *)(iVar6 + 0xc) = *piVar14;
      *(undefined4 *)(iVar6 + 0x10) = uVar9;
      iVar10 = coproc_movefrom_User_R_Thread_and_Process_ID();
      iVar8 = *(int *)(iVar10 + 0x8c);
      FUN_00100d10(DAT_001008f4,iVar8,puVar1[iVar5 * 2 + 0xe6]);
      puVar7 = DAT_001008e8;
      iVar10 = DAT_001008e8[0xe3];
      iVar6 = DAT_001008e8[0xe4] + 2;
      if (iVar5 != iVar6) {
        DAT_001008e8[iVar12] = DAT_001008e8[iVar6];
        uVar9 = puVar7[puVar7[0xe4] * 2 + 0xe4];
        puVar1[iVar5 * 2 + 0xe5] = puVar7[puVar7[0xe4] * 2 + 0xe3];
        puVar1[iVar5 * 2 + 0xe6] = uVar9;
      }
      if (iVar6 != iVar10 + -1) {
        puVar7[iVar6] = puVar7[iVar10 + -1];
      }
      puVar7[0xe3] = puVar7[0xe3] + -1;
      puVar15 = DAT_001008e8;
      iVar5 = puVar7[0xe4] + 2;
      puVar7[0xe4] = puVar7[0xe4] + -1;
      puVar7 = DAT_001008e8;
      iVar10 = puVar15[0xe3];
      if (iVar5 < iVar10) {
        uVar16 = iVar10 - iVar5 & 1;
      }
      else {
        uVar16 = 0;
      }
      iVar12 = iVar5;
      if (iVar5 < (int)(uVar16 + iVar5)) {
        do {
          if (puVar15[iVar12] == iVar8) goto LAB_00100604;
          iVar12 = iVar12 + 1;
        } while (iVar12 < (int)(uVar16 + iVar5));
      }
      for (iVar12 = uVar16 + iVar5; iVar12 < iVar10; iVar12 = iVar12 + 2) {
        if (puVar15[iVar12] == iVar8) goto LAB_00100604;
        if (puVar15[iVar12 + 1] == iVar8) {
          iVar12 = iVar12 + 1;
          goto LAB_00100604;
        }
      }
      iVar12 = -1;
LAB_00100604:
      if (iVar12 < 0) {
        DAT_001008e8[iVar10] = iVar8;
        puVar7[0xe3] = puVar7[0xe3] + 1;
      }
    }
  }
LAB_001008a8:
  iVar10 = puVar2[1];
  goto LAB_0010021c;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
