# `TerminateProcess`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00102764` |
| Size | `0x140` bytes |
| Kind | regular |
| Source | [`00102764_TerminateProcess.c`](../../../src/pm/c/00102764_TerminateProcess.c) |

## Signature

```c
undefined4 nn::svc::TerminateProcess(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `001047b0 FUN_001047b0`
- `00104de8 wrap_TerminateProcess`
- `00104590 FUN_00104590`

## Callees

- `00103658 wrap_ArbitrateAddress_00103658`
- `00103710 FUN_00103710`
- `001035e4 FUN_001035e4`

## Supervisor calls

- `svc 0x76`
- `svc 0x24`

## Referenced data

- `001028a4 undefined4`

## Decompiled body

```c
undefined4
nn::svc::TerminateProcess(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int *piVar1;
  int iVar2;
  int iVar3;
  undefined4 uVar4;
  bool bVar5;
  bool bVar6;
  
  uVar4 = 0;
  wrap_ArbitrateAddress_00103658(param_1 + 0xc);
  iVar3 = *(int *)(param_1 + 8);
  bVar6 = false;
  if (iVar3 != 0) {
    do {
      if (*(char *)(iVar3 + 0x22) == '\x01') {
        bVar6 = true;
      }
      else if (*(char *)(iVar3 + 0x22) == '\x02') {
        uVar4 = *(undefined4 *)(iVar3 + 8);
        software_interrupt(TerminateProcess);
      }
      piVar1 = *(int **)(param_1 + 8);
      iVar2 = 0;
      if (piVar1 != (int *)0x0) {
        iVar2 = *piVar1;
      }
      bVar5 = iVar2 != iVar3;
      if (bVar5) {
        iVar3 = *(int *)(iVar3 + 4);
      }
    } while (bVar5 && iVar3 != 0);
    if (bVar6) {
      FUN_001035e4(param_1 + 0xc);
      iVar3 = *(int *)(param_1 + 0x30);
      software_interrupt(WaitSynchronization1);
      if (-(iVar3 >> 0x1f) != 0) {
        FUN_00103710(iVar3,-(iVar3 >> 0x1f),param_3,param_4);
      }
      if (DAT_001028a4 == iVar3 * 0x400000) {
        wrap_ArbitrateAddress_00103658(param_1 + 0xc);
        iVar3 = *(int *)(param_1 + 8);
        if (iVar3 != 0) {
          do {
            if (*(char *)(iVar3 + 0x22) == '\x01') {
              uVar4 = *(undefined4 *)(iVar3 + 8);
              software_interrupt(TerminateProcess);
            }
            piVar1 = *(int **)(param_1 + 8);
            iVar2 = 0;
            if (piVar1 != (int *)0x0) {
              iVar2 = *piVar1;
            }
            bVar6 = iVar2 != iVar3;
            if (bVar6) {
              iVar3 = *(int *)(iVar3 + 4);
            }
          } while (bVar6 && iVar3 != 0);
        }
        FUN_001035e4(param_1 + 0xc);
        software_interrupt(WaitSynchronization1);
        if (*(int *)(param_1 + 0x30) < 0) {
          FUN_00103710();
        }
      }
      return uVar4;
    }
  }
  FUN_001035e4(param_1 + 0xc);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
