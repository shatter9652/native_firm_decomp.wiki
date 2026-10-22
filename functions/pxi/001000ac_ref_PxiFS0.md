# `ref_PxiFS0`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `001000ac` |
| Size | `0x5e8` bytes |
| Kind | regular |
| Source | [`001000ac_ref_PxiFS0.c`](../../../src/pxi/c/001000ac_ref_PxiFS0.c) |

## Signature

```c
void ref_PxiFS0(void);
```

## Callers

- `00100000 ctr_entry`

## Callees

- `00100a8c FUN_00100a8c`
- `0010253c FUN_0010253c`
- `00102330 FUN_00102330`
- `00100978 FUN_00100978`
- `001023e0 wrap_ArbitrateAddress_001023e0`
- `00102418 FUN_00102418`
- `001026b8 FUN_001026b8`
- `001023c0 FUN_001023c0`
- `00100770 AcceptSession`
- `0010082c FUN_0010082c`
- `001009f0 FUN_001009f0`
- `001022f8 FUN_001022f8`
- `00102740 FUN_00102740`
- `001008e8 FUN_001008e8`
- `00101cc4 FUN_00101cc4`
- `001007f8 FUN_001007f8`
- `00102664 Break`
- `00100994 FUN_00100994`
- `00102728 CreateEvent`
- `00100d28 FUN_00100d28`
- `00100794 FUN_00100794`
- `0010243c wrap_CreateThread`

## Supervisor calls

- `svc 0x23`
- `svc 0x18`
- `svc 0x24`

## Referenced strings

```
00104000 "PxiFS0"
00104007 "PxiFS1"
```

## Referenced data

- `00100694 undefined4`
- `00100698 undefined4`
- `00105004 undefined4`
- `0010069c undefined4`
- `001006a0 undefined4`
- `001006a4 undefined4`
- `001006a8 undefined4`
- `00104044 undefined4`
- `00104050 undefined4`
- `0010404a undefined1`
- `00104056 undefined1`
- `001006ac undefined4`
- `001006b0 undefined4`
- `001006b4 undefined4`
- `0011e1e0 undefined4`
- `001006bc undefined4`
- `001006c0 undefined4`
- `001006c4 undefined4`
- `001006b8 undefined4`
- `001006c8 undefined4`
- `001006cc undefined4`
- `001006d0 undefined4`
- `001006d4 undefined4`
- `001006d8 undefined4`
- `00106000 undefined4`
- `001006dc undefined4`
- `00104048 undefined1`
- `00104054 undefined1`
- `0010404c undefined4`
- `00104058 undefined *`
- `0011bb48 undefined1`
- ...

## Decompiled body

```c
/* WARNING: Type propagation algorithm not settling */

void ref_PxiFS0(void)

{
  undefined1 uVar1;
  char cVar2;
  char cVar3;
  bool bVar4;
  int *piVar5;
  undefined4 uVar6;
  undefined4 uVar7;
  undefined4 uVar8;
  int iVar9;
  undefined4 *puVar10;
  int iVar11;
  int iVar12;
  int iVar13;
  undefined4 uVar14;
  int iVar15;
  int local_b8;
  undefined4 uStack_b4;
  int local_b0;
  undefined4 local_ac [9];
  int local_88;
  int local_84;
  int local_80;
  undefined1 local_7c;
  undefined4 local_78;
  undefined4 local_74;
  undefined4 uStack_70;
  undefined4 uStack_6c;
  undefined4 uStack_68;
  undefined4 local_64 [11];
  int local_38;
  undefined1 local_34;
  int local_30;
  undefined1 local_2c;
  
  FUN_00102740(&local_b0,DAT_00100694,4,10);
  piVar5 = DAT_00100698;
  local_7c = 1;
  local_80 = 0;
  local_2c = 1;
  local_34 = 1;
  local_30 = 0;
  local_38 = 0;
  local_84 = 0;
  local_b8 = 0;
  iVar9 = DAT_0010069c;
  if ((*DAT_00100698 == 0) && (iVar9 = nn::svc::CreateEvent(&local_b8,1), -1 < iVar9)) {
    *piVar5 = local_b8;
    iVar9 = 0;
  }
  if (iVar9 < 0) {
    FUN_001026b8();
  }
  iVar9 = FUN_00100a8c(DAT_001006a0);
  if (iVar9 < 0) {
    nn::svc::Break();
  }
  iVar9 = FUN_0010253c();
  if (iVar9 < 0) {
    nn::svc::Break();
  }
  iVar15 = DAT_001006a8;
  iVar9 = DAT_001006a4;
  iVar13 = 0;
  do {
    puVar10 = (undefined4 *)(iVar15 + iVar13 * 0xc);
    uVar14 = *puVar10;
    cVar2 = *(char *)((int)puVar10 + 6);
    local_88 = FUN_00100794(uVar14);
    iVar11 = FUN_00100978();
    iVar12 = iVar9;
    if (iVar11 != 0) {
      iVar12 = FUN_00100994((int)local_ac + iVar13 * 4,uVar14,local_88,(int)cVar2);
    }
  } while ((-1 < iVar12) && (iVar13 = iVar13 + 1, iVar13 < 9));
  if (iVar12 < 0) {
    nn::svc::Break();
  }
  uVar8 = DAT_001006c4;
  uVar7 = DAT_001006c0;
  uVar6 = DAT_001006bc;
  uVar14 = DAT_001006b4;
  local_64[0] = DAT_001006ac;
  local_b8 = -2;
  uStack_b4 = 0;
  local_78 = 4;
  local_74 = DAT_001006bc;
  uStack_70 = DAT_001006c0;
  uStack_6c = DAT_001006c4;
  iVar9 = wrap_CreateThread(&local_38,&local_78,DAT_001006b8,local_64,DAT_001006b0,DAT_001006b4);
  if (iVar9 < 0) {
    FUN_001026b8();
  }
  local_88 = DAT_001006c8;
  local_b8 = -2;
  uStack_b4 = 0;
  uStack_70 = 4;
  uStack_6c = uVar6;
  uStack_68 = uVar7;
  local_64[0] = uVar8;
  iVar9 = wrap_CreateThread(&local_80,&uStack_70,DAT_001006b8,&local_88,DAT_001006cc,uVar14);
  if (iVar9 < 0) {
    FUN_001026b8();
  }
  local_74 = DAT_001006d0;
  local_b8 = -2;
  uStack_b4 = 0;
  uStack_70 = 4;
  uStack_6c = uVar6;
  uStack_68 = uVar7;
  local_64[0] = uVar8;
  iVar9 = wrap_CreateThread(&local_30,&uStack_70,DAT_001006b8,&local_74,DAT_001006d4,uVar14);
  if (iVar9 < 0) {
    FUN_001026b8();
  }
  FUN_001008e8(DAT_001006d8,0x100);
  iVar9 = FUN_001007f8(&local_84);
  if (iVar9 < 0) {
    nn::svc::Break();
  }
  iVar9 = 0;
  do {
    iVar13 = iVar15 + iVar9 * 0xc;
    uVar14 = *(undefined4 *)(iVar13 + 8);
    iVar12 = DAT_001006dc + (uint)*(byte *)(iVar13 + 4) * 0x14;
    *(undefined1 *)(iVar12 + 0x34) = *(undefined1 *)(iVar13 + 6);
    *(undefined4 *)(iVar12 + 0x24) = uVar14;
    do {
      bVar4 = (bool)hasExclusiveAccess((undefined4 *)(iVar12 + 0x28));
    } while (!bVar4);
    *(undefined4 *)(iVar12 + 0x28) = 1;
    do {
      bVar4 = (bool)hasExclusiveAccess((undefined2 *)(iVar12 + 0x2c));
    } while (!bVar4);
    *(undefined2 *)(iVar12 + 0x2c) = 0;
    iVar9 = iVar9 + 1;
    *(undefined2 *)(iVar12 + 0x2e) = 1;
  } while (iVar9 < 9);
  cVar2 = *(char *)(DAT_001006d8 + 0x10);
  local_b0 = local_84;
  do {
    if (cVar2 != '\0') {
      local_78 = 0x10000;
      *DAT_001006e0 = 1;
      iVar9 = FUN_00101cc4(0,&local_78,0);
      if (iVar9 < 0) {
        nn::svc::Break();
      }
      software_interrupt(WaitSynchronization1);
      if (*DAT_00100698 < 0) {
        FUN_001026b8();
      }
      FUN_00102330(DAT_001006e4);
      software_interrupt(WaitSynchronization1);
      if (local_80 < 0) {
        FUN_001026b8();
      }
      local_7c = 1;
      software_interrupt(WaitSynchronization1);
      if (local_30 < 0) {
        FUN_001026b8();
      }
      local_2c = 1;
      software_interrupt(WaitSynchronization1);
      if (local_38 < 0) {
        FUN_001026b8();
      }
      local_34 = 1;
      if (*DAT_00100698 != 0) {
        software_interrupt(CloseHandle);
        *DAT_00100698 = 0;
      }
      if (local_84 != 0) {
        software_interrupt(CloseHandle);
        local_84 = 0;
      }
      iVar9 = 0;
      do {
        iVar15 = iVar9 * 4;
        software_interrupt(CloseHandle);
        iVar9 = iVar9 + 1;
      } while (iVar9 < 9);
      iVar9 = FUN_001009f0(*(undefined4 *)((int)local_ac + iVar15));
      if (iVar9 < 0) {
        nn::svc::Break();
      }
      iVar9 = FUN_00100d28();
      if (iVar9 < 0) {
        nn::svc::Break();
      }
      if (local_84 != 0) {
        software_interrupt(CloseHandle);
        local_84 = 0;
      }
      FUN_001022f8(&local_38);
      if (local_38 != 0) {
        software_interrupt(CloseHandle);
        local_38 = 0;
      }
      FUN_001022f8(&local_30);
      if (local_30 != 0) {
        software_interrupt(CloseHandle);
        local_30 = 0;
      }
      FUN_001022f8(&local_80);
      if (local_80 != 0) {
        software_interrupt(CloseHandle);
      }
      return;
    }
    local_88 = 0;
    iVar9 = FUN_00102418(&local_88,&local_b0,10,0,0xffffffff,0xffffffff);
    if (iVar9 < 0) {
      nn::svc::Break();
    }
    if (local_88 == 0) {
      iVar9 = FUN_0010082c();
      if (iVar9 < 0) {
        nn::svc::Break();
      }
    }
    else {
      local_78 = 0;
      iVar15 = DAT_001006a8 + (local_88 + -1) * 0xc;
      iVar9 = nn::svc::AcceptSession(&local_78,(&local_b0)[local_88]);
      if (iVar9 < 0) {
        nn::svc::Break();
      }
      uVar14 = local_78;
      iVar9 = DAT_001006dc;
      cVar2 = *(char *)(iVar15 + 4);
      uVar1 = *(undefined1 *)(iVar15 + 5);
      iVar12 = DAT_001006dc + 0xc;
      cVar3 = *(char *)(iVar15 + 6);
      wrap_ArbitrateAddress_001023e0(iVar12);
      iVar13 = 0;
      iVar15 = 0;
      do {
        iVar11 = iVar9 + iVar15 * 0x14;
        if (((*(int *)(iVar11 + 0xdc) != 0) && (*(char *)(iVar11 + 0xe4) == cVar2)) &&
           (iVar13 = iVar13 + 1, cVar3 <= iVar13)) {
          FUN_001023c0(iVar12);
          software_interrupt(CloseHandle);
          goto LAB_001004e0;
        }
        iVar15 = iVar15 + 1;
      } while (iVar15 < 10);
      iVar15 = 0;
      do {
        iVar13 = iVar15;
        if (*(int *)(iVar9 + iVar15 * 0x14 + 0xdc) == 0) break;
        iVar15 = iVar15 + 1;
        iVar13 = -1;
      } while (iVar15 < 10);
      iVar15 = iVar9 + iVar13 * 0x14;
      *(char *)(iVar15 + 0xe4) = cVar2;
      *(undefined4 *)(iVar15 + 0xdc) = uVar14;
      *(undefined1 *)(iVar15 + 0xe7) = uVar1;
      software_interrupt(SignalEvent);
      if (*(int *)(iVar9 + 4) < 0) {
        FUN_001026b8();
      }
      FUN_001023c0(iVar12);
    }
LAB_001004e0:
    cVar2 = *(char *)(DAT_001006d8 + 0x10);
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
