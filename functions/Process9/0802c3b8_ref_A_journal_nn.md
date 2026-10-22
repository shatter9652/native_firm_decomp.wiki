# `ref_A_journal_nn`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802c3b8` |
| Size | `0x134` bytes |
| Kind | regular |
| Source | [`0802c3b8_ref_A_journal_nn.c`](../../../src/Process9/c/0802c3b8_ref_A_journal_nn.c) |

## Signature

```c
undefined4 ref_A_journal_nn(int param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `0802c0d0 FUN_0802c0d0`

## Callees

- `0806166e FUN_0806166e`
- `080615d4 FUN_080615d4`
- `0803052a FUN_0803052a`
- `080615e6 FUN_080615e6`
- `08030620 FUN_08030620`
- `0802e428 FUN_0802e428`
- `080616dc FUN_080616dc`
- `08061c28 FUN_08061c28`
- `0806190c FUN_0806190c`
- `08059700 FUN_08059700`
- `08061590 FUN_08061590`
- `0806156c FUN_0806156c`
- `0802e378 ref_A_journal_nn_0802e378`

## Referenced strings

```
0802c4ec "A:\__journal.nn_"
```

## Referenced data

- `0802c510 undefined4`
- `0802c514 undefined4`
- `0802c518 undefined4`

## Decompiled body

```c
undefined4 ref_A_journal_nn(int param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  bool bVar1;
  int iVar2;
  undefined4 uVar3;
  int *piVar4;
  uint extraout_r1;
  uint uVar5;
  uint uVar6;
  undefined4 extraout_r2;
  uint extraout_r3;
  undefined4 extraout_r3_00;
  int iVar7;
  uint uVar8;
  longlong lVar9;
  uint in_stack_ffffffc0;
  undefined2 uVar11;
  uint uVar10;
  int *local_30;
  int local_2c [4];
  int iStack_1c;
  int local_18;
  
  uVar11 = (undefined2)(in_stack_ffffffc0 >> 0x10);
  uVar8 = *(uint *)(param_1 + 0x38);
  iStack_1c = param_1;
  local_18 = param_2;
  FUN_08061c28((undefined4 *)&stack0xffffffc0,(byte *)L"A:\\__journal.nn_",0x24,param_4);
  uVar10 = CONCAT22(uVar11,(short)*(undefined4 *)(param_1 + 8) + 0x41);
  iVar2 = FUN_0803052a(&stack0xffffffc0);
  if (iVar2 == 0) {
    iVar2 = FUN_08059700(param_1,uVar8,(uint *)&stack0xffffffc0);
    if (iVar2 == 0) {
      return 0;
    }
    iVar2 = *(int *)(param_1 + 0x2c);
    uVar5 = DAT_0802c510;
    if ((((iVar2 != 3) && (uVar5 = DAT_0802c514, iVar2 != 4)) &&
        (uVar5 = DAT_0802c518, uVar6 = extraout_r1, iVar2 != 8)) || (uVar6 = uVar5, uVar10 != uVar5)
       ) {
      if (uVar10 != 0) {
        uVar3 = 100;
        goto LAB_0802c414;
      }
      iVar2 = FUN_08030620(param_1,uVar6,extraout_r2,extraout_r3);
      if (iVar2 == 0) {
        return 0;
      }
    }
    piVar4 = (int *)FUN_080615d4(param_1,local_18 * *(int *)(param_1 + 0x54));
    lVar9 = FUN_0806166e(param_1,uVar8 - (int)piVar4,*(uint *)(param_1 + 0x38),piVar4,
                         (int *)*(uint *)(param_1 + 0x38),(uint *)&local_30,local_2c);
    uVar8 = (uint)lVar9;
    if (((uVar8 == 0) || (local_30 < piVar4)) || (local_2c[0] != 0)) {
      lVar9 = FUN_0806166e(param_1,0,*(uint *)(param_1 + 0x38),piVar4,
                           (int *)*(uint *)(param_1 + 0x38),(uint *)&local_30,local_2c);
      uVar8 = (uint)lVar9;
      if (uVar8 == 0) {
        return 0;
      }
      if (local_30 < piVar4) {
        return 0;
      }
      if (local_2c[0] != 0) {
        return 0;
      }
    }
    iVar2 = FUN_080615e6(param_1,(undefined1 *)0x0,0,3,0,uVar8,(uint)piVar4);
    if (iVar2 == 0) {
      return 0;
    }
    bVar1 = FUN_08061590(param_1);
    if (bVar1) {
      uVar8 = FUN_0806156c(param_1,uVar8);
      iVar7 = uVar8 + *(int *)(param_1 + 0xb0);
      iVar2 = FUN_0802e428(param_1,iVar7,local_18);
      if (iVar2 == 0) {
        return 0;
      }
      iVar2 = ref_A_journal_nn_0802e378(param_1,iVar7,local_18,extraout_r3_00);
      if (iVar2 != 0) {
        return 1;
      }
      return 0;
    }
    iVar2 = FUN_080616dc();
    if (iVar2 != 0) {
      return 0;
    }
    uVar3 = 0x49;
  }
  else {
    uVar3 = 3;
  }
LAB_0802c414:
  FUN_0806190c(uVar3);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
