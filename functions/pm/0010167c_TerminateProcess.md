# `TerminateProcess`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `0010167c` |
| Size | `0x498` bytes |
| Kind | regular |
| Source | [`0010167c_TerminateProcess.c`](../../../src/pm/c/0010167c_TerminateProcess.c) |

## Signature

```c
int nn::svc::TerminateProcess(int param_1,int param_2,int *param_3,undefined4 param_4,undefined4 param_5,undefined4 param_6,undefined4 param_7,undefined4 param_8,int param_9);
```

## Callers

- `001029d4 TerminateProcess`
- `001032d4 TerminateProcess`

## Callees

- `00103658 wrap_ArbitrateAddress_00103658`
- `00102d7c FUN_00102d7c`
- `00103288 FUN_00103288`
- `00101e74 DebugActiveProcess`
- `00103414 FUN_00103414`
- `00102d04 wrap_ArbitrateAddress`
- `001035e4 FUN_001035e4`
- `00102054 SetResourceLimitValues`
- `001032d4 TerminateProcess`
- `00102c2c FUN_00102c2c`

## Supervisor calls

- `svc 0x76`

## Referenced data

- `00101b14 undefined4`
- `00106070 undefined4`
- `00106074 undefined4`

## Decompiled body

```c
int nn::svc::TerminateProcess
              (int param_1,int param_2,int *param_3,undefined4 param_4,undefined4 param_5,
              undefined4 param_6,undefined4 param_7,undefined4 param_8,int param_9)

{
  ulonglong uVar1;
  uint *puVar2;
  int iVar3;
  uint uVar4;
  code *pcVar5;
  uint *puVar6;
  int iVar7;
  uint *puVar8;
  uint uVar9;
  ulonglong *puVar10;
  int *piVar11;
  uint uVar12;
  int iVar13;
  int iVar14;
  undefined4 uVar15;
  int iVar16;
  code *pcVar17;
  undefined4 *puVar18;
  uint uVar19;
  int iVar20;
  bool bVar21;
  ulonglong uVar22;
  int local_94;
  uint local_90;
  int local_8c;
  undefined4 local_64;
  int local_58;
  uint *local_54;
  int local_50;
  undefined4 *local_4c;
  uint local_48;
  undefined4 uStack_44;
  undefined1 local_40;
  int local_34;
  int iStack_30;
  int *piStack_2c;
  undefined4 uStack_28;
  
  local_34 = param_1;
  iStack_30 = param_2;
  piStack_2c = param_3;
  uStack_28 = param_4;
  local_94 = SetResourceLimitValues(param_1,param_3,param_5,param_6,param_7,param_8,param_9);
  if (-1 < local_94) {
    if ((param_2 == 0) ||
       (local_94 = DebugActiveProcess(param_2,*(undefined4 *)(*param_3 + 0xc)), -1 < local_94)) {
      FUN_00103414(&local_58,local_34 + 0x3c);
      puVar2 = local_54;
      iVar3 = FUN_00102d7c(param_9 + 0x40,0x30);
      FUN_00102c2c(puVar2,0x270);
      iVar20 = 0;
      iVar13 = 0;
      local_8c = iVar20;
      if (0 < iVar3) {
        do {
          puVar8 = (uint *)(param_9 + 0x40 + iVar13 * 8);
          uVar4 = *puVar8;
          uVar9 = puVar8[1];
          local_8c = iVar20;
          if (uVar4 >> 0x1c == 0) {
            uVar4 = uVar4 & 0xfffffff;
            for (puVar8 = puVar2; (puVar8 != puVar2 && (*puVar8 != uVar4 || puVar8[1] != uVar9));
                puVar8 = puVar8 + 2) {
            }
            if (puVar8 == puVar2) {
              puVar2[iVar20 * 2] = uVar4;
              (puVar2 + iVar20 * 2)[1] = uVar9;
              local_8c = iVar20 + 1;
              *(undefined1 *)((int)puVar2 + iVar20 + 0x180) = 1;
            }
            else {
              iVar20 = (int)puVar8 - (int)puVar2 >> 3;
              *(char *)((int)puVar2 + iVar20 + 0x180) =
                   *(char *)((int)puVar2 + iVar20 + 0x180) + '\x01';
            }
          }
          iVar13 = iVar13 + 1;
          iVar20 = local_8c;
        } while (iVar13 < iVar3);
      }
      FUN_00103414(&local_50,local_34 + 0x3c);
      iVar20 = local_34;
      local_64 = 0;
      puVar8 = (uint *)(local_34 + 8);
      wrap_ArbitrateAddress_00103658(local_34 + 0xc);
      iVar3 = 0;
      if (0 < local_8c) {
        do {
          puVar10 = (ulonglong *)(puVar2 + iVar3 * 2);
          uVar4 = *puVar8;
          uVar9 = (uint)*puVar10;
          uVar15 = *(undefined4 *)((int)puVar10 + 4);
          uVar1 = *puVar10;
          pcVar17 = (code *)*DAT_00101b14;
          uVar19 = DAT_00101b14[1];
          if (uVar4 != 0) {
            do {
              piVar11 = (int *)(uVar4 + ((int)uVar19 >> 1));
              pcVar5 = pcVar17;
              if ((uVar19 & 1) != 0) {
                pcVar5 = *(code **)(pcVar17 + *piVar11);
              }
              uVar22 = (*pcVar5)(piVar11);
              if (uVar22 == (uVar1 & 0xffffffffffffff00)) goto LAB_001018a0;
              puVar6 = (uint *)*puVar8;
              if (puVar6 == (uint *)0x0) {
                uVar12 = 0;
              }
              else {
                uVar12 = *puVar6;
              }
              bVar21 = uVar12 != uVar4;
              if (bVar21) {
                uVar4 = *(uint *)(uVar4 + 4);
              }
            } while (bVar21 && uVar4 != 0);
          }
          uVar4 = 0;
LAB_001018a0:
          local_90 = uVar4;
          if (uVar4 == 0) {
            local_40 = 0;
            local_48 = uVar9;
            uStack_44 = uVar15;
            local_94 = svc::TerminateProcess(local_34,&local_90,local_4c,&local_48,local_64);
            iVar13 = local_8c;
            if (local_94 < 0) {
              FUN_001035e4(iVar20 + 0xc);
              wrap_ArbitrateAddress_00103658(local_50 + 0x38);
              *local_4c = *(undefined4 *)(local_50 + 0x24);
              *(undefined4 **)(local_50 + 0x24) = local_4c;
              *(int *)(local_50 + 0x2c) = *(int *)(local_50 + 0x2c) + -1;
              FUN_001035e4(local_50 + 0x38);
              wrap_ArbitrateAddress(local_50 + 0x30,1);
              wrap_ArbitrateAddress_00103658();
              *local_54 = *(uint *)(local_58 + 0x24);
              *(uint **)(local_58 + 0x24) = local_54;
              *(int *)(local_58 + 0x2c) = *(int *)(local_58 + 0x2c) + -1;
              FUN_001035e4(local_58 + 0x38);
              wrap_ArbitrateAddress(local_58 + 0x30,1);
              return local_94;
            }
            *(ushort *)(local_90 + 0x20) = *(ushort *)(local_90 + 0x20) | 0xc;
            puVar18 = local_4c + 0x10;
            iVar7 = FUN_00102d7c(puVar18,0x30);
            iVar14 = 0;
            iVar16 = iVar13;
            local_8c = iVar13;
            if (0 < iVar7) {
              do {
                uVar9 = puVar18[iVar14 * 2];
                uVar4 = (puVar18 + iVar14 * 2)[1];
                local_8c = iVar16;
                if (uVar9 >> 0x1c == 0) {
                  uVar9 = uVar9 & 0xfffffff;
                  for (puVar6 = puVar2;
                      (puVar6 != puVar2 + iVar13 * 2 && (*puVar6 != uVar9 || puVar6[1] != uVar4));
                      puVar6 = puVar6 + 2) {
                  }
                  if (puVar6 == puVar2 + iVar13 * 2) {
                    puVar2[iVar16 * 2] = uVar9;
                    (puVar2 + iVar16 * 2)[1] = uVar4;
                    local_8c = iVar16 + 1;
                    *(undefined1 *)((int)puVar2 + iVar16 + 0x180) = 1;
                  }
                  else {
                    iVar16 = (int)puVar6 - (int)puVar2 >> 3;
                    *(char *)((int)puVar2 + iVar16 + 0x180) =
                         *(char *)((int)puVar2 + iVar16 + 0x180) + '\x01';
                  }
                }
                iVar14 = iVar14 + 1;
                iVar16 = local_8c;
              } while (iVar14 < iVar7);
            }
          }
          else if ((*(ushort *)(uVar4 + 0x20) & 8) != 0) {
            *(char *)(uVar4 + 0x23) = *(char *)(uVar4 + 0x23) + '\x01';
          }
          iVar13 = iVar3 + 1;
          puVar2[iVar3 + 0x6c] = local_90;
          iVar3 = iVar13;
        } while (iVar13 < local_8c);
      }
      iVar3 = 0;
      if (0 < local_8c) {
        do {
          uVar4 = puVar2[iVar3 + 0x6c];
          if ((*(ushort *)(uVar4 + 0x20) & 8) != 0) {
            *(char *)(uVar4 + 0x23) =
                 *(char *)(uVar4 + 0x23) + *(char *)((int)puVar2 + iVar3 + 0x180) + -1;
          }
          iVar3 = iVar3 + 1;
        } while (iVar3 < local_8c);
      }
      FUN_001035e4(iVar20 + 0xc);
      FUN_00103288(&local_50);
      FUN_00103288(&local_58);
      return local_94;
    }
    *(ushort *)(*param_3 + 0x20) = *(ushort *)(*param_3 + 0x20) & 0xfffe;
    software_interrupt(TerminateProcess);
  }
  return local_94;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
