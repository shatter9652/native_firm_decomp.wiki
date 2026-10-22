# `SetResourceLimitValues`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00102054` |
| Size | `0x358` bytes |
| Kind | regular |
| Source | [`00102054_SetResourceLimitValues.c`](../../../src/pm/c/00102054_SetResourceLimitValues.c) |

## Signature

```c
int nn::svc::SetResourceLimitValues(int param_1,undefined4 *param_2,int param_3,int param_4,int param_5,ushort param_6,int param_7);
```

## Callers

- `0010167c TerminateProcess`
- `001032d4 TerminateProcess`

## Callees

- `00103658 wrap_ArbitrateAddress_00103658`
- `00103710 FUN_00103710`
- `00103bcc FUN_00103bcc`
- `00102cb0 Break`
- `001038a4 SetProcessResourceLimits`
- `00102d7c FUN_00102d7c`
- `00103604 FUN_00103604`
- `001035e4 FUN_001035e4`
- `0010388c GetProcessId`

## Supervisor calls

- `svc 0x23`
- `svc 0x79`
- `svc 0x7c`
- `svc 0x18`

## Referenced data

- `001023ac undefined4`
- `001023b0 undefined4`
- `00106054 undefined4`
- `001023b4 undefined4`
- `00107000 undefined4`
- `00107004 undefined4`
- `001023b8 undefined4`
- `001060d8 undefined4`
- `001060e8 undefined4`
- `001060dc undefined4`
- `001060ec undefined4`
- `001060e0 undefined4`
- `001060e4 undefined4`
- `001023bc undefined4`
- `00107008 undefined4`

## Decompiled body

```c
/* WARNING: Removing unreachable block (ram,0x001021f8) */
/* WARNING: Removing unreachable block (ram,0x001022f8) */
/* WARNING: Removing unreachable block (ram,0x001022bc) */

int nn::svc::SetResourceLimitValues
              (int param_1,undefined4 *param_2,int param_3,int param_4,int param_5,ushort param_6,
              int param_7)

{
  uint uVar1;
  int iVar2;
  byte bVar3;
  int iVar4;
  int *piVar5;
  int iVar6;
  int *piVar7;
  int iVar8;
  uint *puVar9;
  ushort uVar10;
  bool bVar11;
  bool bVar12;
  int local_2c;
  int local_28;
  
  local_2c = 0;
  iVar4 = DAT_001023ac;
  if ((-1 < *(int *)(param_5 + 4) * 0x10000000) && (iVar4 = FUN_00103bcc(&local_2c), -1 < iVar4)) {
    iVar4 = GetProcessId(&local_28,local_2c);
    if (-1 < iVar4) {
      uVar10 = 0;
      if ((param_6 & 4) != 0) {
        uVar10 = (param_6 & 0xf0) << 8 | 1;
      }
      if (((param_6 & 2) != 0) && (iVar4 = FUN_00102d7c(param_7 + 0x40,1), iVar4 != 0)) {
        uVar10 = uVar10 | 4;
      }
      piVar5 = (int *)FUN_00103604(0x24);
      if (piVar5 == (int *)0x0) {
        piVar5 = (int *)0x0;
      }
      else {
        iVar4 = *(int *)(param_7 + 0x200);
        iVar8 = *(int *)(param_7 + 0x204);
        *piVar5 = 0;
        piVar5[1] = 0;
        piVar5[6] = param_3;
        piVar5[4] = iVar4;
        piVar5[5] = iVar8;
        piVar5[2] = local_2c;
        piVar5[3] = local_28;
        piVar5[7] = param_4;
        *(ushort *)(piVar5 + 8) = uVar10;
        *(undefined1 *)((int)piVar5 + 0x22) = 0;
        *(undefined1 *)((int)piVar5 + 0x23) = 1;
      }
      iVar4 = SetProcessResourceLimits(param_1,piVar5,param_5,param_7);
      iVar8 = DAT_001023b0;
      if (-1 < iVar4) {
        if ((param_6 & 1) != 0) {
          bVar3 = *(byte *)(param_7 + 0x210);
          software_interrupt(SetResourceLimitValues);
          iVar6 = -(*(int *)(param_1 + 0x20) >> 0x1f);
          if (iVar6 != 0) {
            Break(*(int *)(param_1 + 0x20),0x1021b8,iVar6,1,0,0,*(undefined4 *)(DAT_001023b0 + 0xc))
            ;
          }
          if (bVar3 == 0) {
            *(undefined1 *)(param_1 + 0x36) = 0x50;
            uVar1 = *(uint *)(param_7 + 0x200) >> 8 & 0xfffff;
            bVar12 = uVar1 <= *DAT_001023b4;
            bVar11 = *DAT_001023b4 == uVar1;
            if (!bVar12 || bVar11) {
              bVar12 = DAT_001023b4[1] <= uVar1;
              bVar11 = uVar1 == DAT_001023b4[1];
            }
            if (!bVar12 || bVar11) {
              iVar6 = 0;
              do {
                puVar9 = (uint *)(DAT_001023b8 + iVar6 * 8);
                if (*puVar9 == uVar1) {
                  iVar6 = *(int *)(DAT_001023b8 + iVar6 * 8 + 4);
LAB_00102294:
                  if (0x62 < iVar6 - 0x65U) goto LAB_001022dc;
                  software_interrupt(KernelSetState);
                  iVar6 = iVar6 + -100;
                  goto LAB_001022fc;
                }
                if (puVar9[2] == uVar1) {
                  iVar6 = *(int *)(DAT_001023b8 + iVar6 * 8 + 0xc);
                  goto LAB_00102294;
                }
                iVar6 = iVar6 + 2;
              } while (iVar6 < 0x10);
            }
            iVar6 = 0;
LAB_001022dc:
            software_interrupt(KernelSetState);
LAB_001022fc:
            software_interrupt(SetResourceLimitValues);
            iVar2 = -(*(int *)(param_1 + 0x20) >> 0x1f);
            if (iVar2 != 0) {
              Break(*(int *)(param_1 + 0x20),0x102328,iVar2,1,iVar6,iVar6 >> 0x1f,
                    *(undefined4 *)(iVar8 + 0xc));
            }
          }
          else if ((bVar3 & 0x80) == 0) {
            *(byte *)(param_1 + 0x36) = bVar3;
            software_interrupt(KernelSetState);
          }
          else {
            *(byte *)(param_1 + 0x36) = bVar3 & 0x7f;
            software_interrupt(KernelSetState);
          }
          *(undefined1 *)(param_1 + 0x37) = 0;
        }
        if (param_2 != (undefined4 *)0x0) {
          *param_2 = piVar5;
        }
        wrap_ArbitrateAddress_00103658(param_1 + 0xc);
        piVar7 = *(int **)(param_1 + 8);
        if (piVar7 == (int *)0x0) {
          piVar5[1] = (int)piVar5;
          *piVar5 = (int)piVar5;
          *(int **)(param_1 + 8) = piVar5;
        }
        else {
          piVar5[1] = (int)piVar7;
          *(int **)(*piVar7 + 4) = piVar5;
          *piVar5 = *piVar7;
          *piVar7 = (int)piVar5;
        }
        FUN_001035e4(param_1 + 0xc);
        software_interrupt(SignalEvent);
        if (*DAT_001023bc < 0) {
          FUN_00103710();
        }
        return iVar4;
      }
    }
    software_interrupt(CloseHandle);
  }
  return iVar4;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
