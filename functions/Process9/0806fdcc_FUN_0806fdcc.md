# `FUN_0806fdcc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0806fdcc` |
| Size | `0x1c4` bytes |
| Kind | regular |
| Source | [`0806fdcc_FUN_0806fdcc.c`](../../../src/Process9/c/0806fdcc_FUN_0806fdcc.c) |

## Signature

```c
uint FUN_0806fdcc(uint param_1);
```

## Callers

- `08059210 FUN_08059210`
- `0806ee40 FUN_0806ee40`

## Callees

- `08061dbc FUN_08061dbc`
- `08061d68 FUN_08061d68`
- `08070e04 FUN_08070e04`
- `08030b6c FUN_08030b6c`
- `080647ac FUN_080647ac`
- `0805da88 FUN_0805da88`
- `0805ba14 FUN_0805ba14`
- `0805da60 FUN_0805da60`
- `0807bb24 FUN_0807bb24`
- `0805c5a2 FUN_0805c5a2`
- `0805c440 FUN_0805c440`
- `0805c62c FUN_0805c62c`
- `0803192a FUN_0803192a`
- `08061c28 FUN_08061c28`
- `08070240 FUN_08070240`
- `080702a8 FUN_080702a8`
- `08061bfc wrap_Break_08061bfc`
- `0805b1a4 FUN_0805b1a4`
- `0805a7e0 FUN_0805a7e0`

## Referenced data

- `0806ff90 undefined4`
- `0806ff94 undefined4`
- `0806ff98 undefined4`
- `0806ff9c undefined4`
- `0806ffa0 undefined4`
- `0806ffa4 undefined4`
- `0806ffac undefined4`
- `0806ffa8 undefined4`
- `0806ffb0 undefined4`
- `0806ffb4 undefined4`
- `0806ffb8 undefined4`

## Decompiled body

```c
uint FUN_0806fdcc(uint param_1)

{
  uint *puVar1;
  undefined4 *puVar2;
  bool bVar3;
  uint uVar4;
  uint *puVar5;
  int iVar6;
  uint uVar7;
  int iVar8;
  uint extraout_r3;
  uint extraout_r3_00;
  uint extraout_r3_01;
  undefined4 extraout_r3_02;
  undefined1 uVar9;
  undefined1 uVar10;
  undefined4 *puVar11;
  undefined8 uVar15;
  longlong lVar16;
  int *piVar12;
  undefined4 *puVar13;
  int *piVar14;
  
  iVar8 = DAT_0806ff90;
  puVar11 = (undefined4 *)(&stack0xffffffec + DAT_0806ff90);
  piVar12 = (int *)(&stack0xffffffec + DAT_0806ff90);
  puVar13 = (undefined4 *)(&stack0xffffffec + DAT_0806ff90);
  piVar14 = (int *)(&stack0xffffffec + DAT_0806ff90);
  puVar1 = (uint *)(&stack0x00000090 + DAT_0806ff90);
  *(undefined4 *)(&stack0xffffffec + DAT_0806ff90) = 0x200;
  uVar4 = FUN_080647ac(param_1,puVar1,0,0,*(int *)(&stack0xffffffec + DAT_0806ff90));
  if ((int)uVar4 < 0) {
    return uVar4;
  }
  puVar5 = (uint *)(param_1 + 0x10);
  *(uint **)(&stack0xfffffff8 + iVar8) = puVar5;
  FUN_08061dbc(puVar5,(uint *)(&stack0x00000190 + iVar8),0x100,extraout_r3);
  iVar6 = FUN_0805a7e0(DAT_0806ff94,puVar5,4);
  uVar4 = 0;
  if (iVar6 != 0) {
    uVar4 = DAT_0806ff98;
  }
  if ((int)uVar4 < 0) {
    return uVar4;
  }
  FUN_08061dbc((uint *)(param_1 + 0x170),puVar1,0x10,extraout_r3_00);
  FUN_0805da60((undefined4 *)(&stack0x00000290 + iVar8));
  *(undefined1 **)(&stack0x00000000 + iVar8) = &stack0x00000290 + iVar8;
  *(undefined4 *)(&stack0xfffffffc + iVar8) = DAT_0806ff9c;
  *(int *)(&stack0x00000088 + iVar8) = *(int *)(&stack0xfffffff8 + iVar8);
  bVar3 = FUN_0807bb24(*(int *)(&stack0xfffffff8 + iVar8));
  uVar9 = 0;
  if (bVar3) {
    *puVar11 = 0;
    uVar4 = FUN_0805da88(*(uint **)(&stack0x00000000 + iVar8),DAT_0806ffa0,
                         (uint *)(&stack0xfffffffc + iVar8),0x800,*piVar12);
    if ((int)uVar4 < 0) {
      wrap_Break_08061bfc();
    }
LAB_0806fe7a:
    uVar4 = 0;
  }
  else {
    uVar4 = FUN_08070240(param_1,(int)(&stack0x0000049c + iVar8));
    if (-1 < (int)uVar4) {
      *puVar13 = 0;
      uVar4 = FUN_0805da88(*(uint **)(&stack0x00000000 + iVar8),
                           (uint *)(&stack0xffffffec + DAT_0806ffa4 + iVar8),
                           (uint *)(&stack0xfffffffc + iVar8),0x800,*piVar14);
      if (-1 < (int)uVar4) goto LAB_0806fe7a;
    }
  }
  if (-1 < (int)uVar4) {
    *(undefined4 *)(&stack0xfffffffc + iVar8) = DAT_0806ffac;
    *(undefined4 *)(&stack0x00000004 + iVar8) = 0;
    *(undefined4 *)(&stack0x00000008 + iVar8) = 0;
    *(undefined1 **)(&stack0x00000084 + iVar8) = &stack0xffffffec + DAT_0806ffa8 + iVar8;
    *(undefined4 *)(&stack0x0000002c + iVar8) = 0;
    *(undefined4 *)(&stack0x00000030 + iVar8) = 0;
    *(undefined4 *)(&stack0x00000074 + iVar8) = 0;
    (&stack0x0000007c)[iVar8] = 0;
    (&stack0x0000007d)[iVar8] = 0;
    uVar15 = FUN_08070e04((int *)(&stack0xfffffffc + iVar8),0,
                          *(undefined4 *)(&stack0x00000088 + iVar8),0x100);
    if ((int)uVar15 < 0) {
      wrap_Break_08061bfc();
    }
    puVar5 = (uint *)FUN_0805b1a4((int *)(&stack0xfffffffc + iVar8));
    FUN_08061dbc(*(uint **)(&stack0x00000084 + iVar8),puVar5,0x20,extraout_r3_01);
    *(undefined4 *)(&stack0xfffffff0 + iVar8) = DAT_0806ffb0;
    FUN_0805c440((int)(&stack0xfffffff0 + iVar8),(int)(&stack0x00000290 + iVar8));
    uVar7 = FUN_0805c62c((undefined4 *)(&stack0xfffffff0 + iVar8),
                         (int)(&stack0xffffffec + DAT_0806ffa8 + iVar8),puVar1);
    uVar4 = DAT_0806ffb4;
    if (-1 < (int)uVar7) {
      uVar4 = 0;
    }
  }
  if ((int)uVar4 < 0) {
    return uVar4;
  }
  lVar16 = FUN_0805ba14(*(uint *)(*(int *)(&stack0xfffffff8 + iVar8) + 0xa4),0,
                        *(byte *)(*(int *)(&stack0xfffffff8 + iVar8) + 0x8e) + 9);
  iVar6 = (int)((ulonglong)lVar16 >> 0x20);
  bVar3 = (int)lVar16 != 0;
  if ((int)(-(uint)bVar3 - iVar6) < 0 == (SBORROW4(0,iVar6) != SBORROW4(-iVar6,(uint)bVar3))) {
    FUN_08061d68((undefined4 *)(param_1 + 0x110),0x60);
  }
  else {
    puVar2 = (undefined4 *)(&stack0xfffffff4 + iVar8);
    FUN_0803192a(puVar2);
    uVar4 = DAT_0806ffb8;
    if ((*(int *)(&stack0xfffffff4 + iVar8) == 0) ||
       (uVar4 = FUN_08030b6c(param_1,*(int *)(&stack0xfffffff4 + iVar8)), (int)uVar4 < 0)) {
      FUN_0805c5a2(puVar2);
      goto LAB_0806ff82;
    }
    FUN_08061c28((undefined4 *)(param_1 + 0x110),*(byte **)(&stack0xfffffff4 + iVar8),0x60,
                 extraout_r3_02);
    FUN_0805c5a2(puVar2);
    uVar7 = 0;
    uVar4 = 0;
    do {
      uVar10 = (undefined1)uVar7;
      iVar6 = uVar4 * 0x10 + param_1;
      iVar8 = *(int *)(iVar6 + 0x110);
      iVar6 = *(int *)(iVar6 + 0x114);
      if (iVar8 == 0 && iVar6 == 0) break;
      iVar8 = FUN_080702a8(iVar8,iVar6);
      if (iVar8 != 0) {
        uVar7 = 1 << (uVar4 & 0xff) & 0xffU | uVar7;
      }
      uVar10 = (undefined1)uVar7;
      uVar4 = uVar4 + 1;
    } while ((int)uVar4 < 6);
    uVar9 = (undefined1)uVar4;
    *(undefined1 *)(param_1 + 0xd) = uVar10;
  }
  uVar4 = 0;
  *(undefined1 *)(param_1 + 0xc) = uVar9;
LAB_0806ff82:
  if (-1 < (int)uVar4) {
    uVar4 = 0;
  }
  return uVar4;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
