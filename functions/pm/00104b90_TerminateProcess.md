# `TerminateProcess`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00104b90` |
| Size | `0x1a0` bytes |
| Kind | regular |
| Source | [`00104b90_TerminateProcess.c`](../../../src/pm/c/00104b90_TerminateProcess.c) |

## Signature

```c
int nn::svc::TerminateProcess(int *param_1,undefined4 param_2);
```

## Callers

- `00105494 FUN_00105494`
- `00103fe0 SetResourceLimitValues`

## Callees

- `00103658 wrap_ArbitrateAddress_00103658`
- `00105944 FUN_00105944`
- `00102cb4 FUN_00102cb4`
- `00102cb0 Break`
- `001031b0 FUN_001031b0`
- `00103154 Run`
- `00103288 FUN_00103288`
- `00101e74 DebugActiveProcess`
- `00103414 FUN_00103414`
- `001035e4 FUN_001035e4`

## Supervisor calls

- `svc 0x76`

## Referenced data

- `00104d30 undefined4`
- `00104d34 undefined4`
- `00106048 undefined4`
- `00106060 undefined4`
- `00106064 undefined4`
- `00104d38 undefined4`
- `00104d3c undefined4`

## Decompiled body

```c
int nn::svc::TerminateProcess(int *param_1,undefined4 param_2)

{
  int *piVar1;
  int iVar2;
  int iVar3;
  code *pcVar4;
  int iVar5;
  int iVar6;
  code *pcVar7;
  int iVar8;
  uint uVar9;
  undefined8 uVar10;
  undefined1 auStack_48 [4];
  int local_44;
  int local_40;
  undefined4 local_3c;
  undefined4 uStack_38;
  undefined4 local_34;
  undefined4 local_30;
  int *piStack_2c;
  undefined4 local_28;
  
  iVar3 = DAT_00104d34;
  piVar1 = DAT_00104d30;
  iVar8 = param_1[0xe];
  if (iVar8 != *DAT_00104d30) {
    param_1[0xe] = *DAT_00104d30;
    piStack_2c = param_1;
    local_28 = param_2;
    FUN_00103414(auStack_48,param_1 + 0xf);
    wrap_ArbitrateAddress_00103658(param_1 + 3);
    pcVar7 = (code *)piVar1[6];
    uVar9 = piVar1[7];
    for (iVar5 = param_1[2]; iVar5 != 0; iVar5 = *(int *)(iVar5 + 4)) {
      pcVar4 = pcVar7;
      if ((uVar9 & 1) != 0) {
        pcVar4 = *(code **)(pcVar7 + *(int *)(iVar5 + ((int)uVar9 >> 1)));
      }
      uVar10 = (*pcVar4)();
      iVar2 = (int)((ulonglong)uVar10 >> 0x20);
      iVar6 = iVar5;
      if ((int)uVar10 == iVar8) {
LAB_00104c28:
        if (iVar6 != 0) {
          iVar3 = FUN_001031b0(local_44,iVar2,*(undefined4 *)(iVar6 + 0x18),
                               *(undefined4 *)(iVar6 + 0x1c));
          if ((-1 < iVar3) &&
             (iVar3 = DebugActiveProcess(local_28,*(undefined4 *)(iVar6 + 0xc)), -1 < iVar3)) {
            local_40 = (int)*(char *)(DAT_00104d38 + local_44);
            local_3c = *(undefined4 *)(local_44 + 0x1c);
            uStack_38 = 0;
            local_34 = 0;
            local_30 = 0;
            iVar3 = Run(*(undefined4 *)(iVar6 + 8),&local_40);
            if (-1 < iVar3) {
              *param_1 = iVar6;
              iVar8 = FUN_00102cb4(0x10c,0);
              if ((iVar8 == DAT_00104d3c) && (iVar8 < 0)) {
                Break(iVar8,0x104d0c);
              }
              goto LAB_00104d10;
            }
          }
          *(ushort *)(iVar6 + 0x20) = *(ushort *)(iVar6 + 0x20) & 0xfffe;
          software_interrupt(TerminateProcess);
LAB_00104d10:
          FUN_001035e4(param_1 + 3);
          FUN_00103288(auStack_48);
          return iVar3;
        }
        break;
      }
      piVar1 = (int *)param_1[2];
      iVar2 = 0;
      if (piVar1 != (int *)0x0) {
        iVar2 = *piVar1;
      }
      if (iVar2 == iVar5) {
        iVar6 = 0;
        iVar2 = iVar5;
        goto LAB_00104c28;
      }
    }
    FUN_001035e4(param_1 + 3);
    FUN_00103288(auStack_48);
  }
  return iVar3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
