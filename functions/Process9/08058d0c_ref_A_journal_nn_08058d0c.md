# `ref_A_journal_nn_08058d0c`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08058d0c` |
| Size | `0x100` bytes |
| Kind | regular |
| Source | [`08058d0c_ref_A_journal_nn_08058d0c.c`](../../../src/Process9/c/08058d0c_ref_A_journal_nn_08058d0c.c) |

## Signature

```c
undefined4 ref_A_journal_nn_08058d0c(uint param_1,int *param_2,int *param_3,undefined4 param_4);
```

## Callers

- `08058754 FUN_08058754`
- `0802d9f4 ref_A_journal_nn_0802d9f4`
- `08037c9a wrap_A_journal_nn_08058d0c`

## Callees

- `0802e428 FUN_0802e428`
- `08061c28 FUN_08061c28`
- `08030546 FUN_08030546`
- `08061e90 FUN_08061e90`
- `0803062c FUN_0803062c`
- `0805f0b4 FUN_0805f0b4`
- `0806156c FUN_0806156c`
- `0802e378 ref_A_journal_nn_0802e378`

## Referenced strings

```
08058e0c "A:\__journal.nn_"
```

## Decompiled body

```c
undefined4 ref_A_journal_nn_08058d0c(uint param_1,int *param_2,int *param_3,undefined4 param_4)

{
  uint uVar1;
  int iVar2;
  undefined4 extraout_r3;
  int iVar3;
  int iVar4;
  bool bVar5;
  longlong lVar6;
  undefined8 uVar7;
  int local_78;
  int local_74;
  uint local_70;
  int local_6c;
  uint local_68 [9];
  int local_44;
  undefined4 local_40;
  undefined1 auStack_3c [4];
  uint local_38;
  uint local_30;
  uint local_20;
  int *piStack_1c;
  int *piStack_18;
  
  local_40 = 0;
  local_44 = param_1 + 0xc0;
  local_6c = *(int *)(param_1 + 0xc4);
  *(undefined4 *)(param_1 + 0xc4) = 0;
  if (((local_6c == 0) || (*(int *)(local_6c + 0x40) == 0)) ||
     (param_4 = 0, *(int *)(local_6c + 0x2c) == 0)) {
    iVar4 = 1;
    iVar3 = 0;
    local_74 = 1;
    local_78 = 0;
    local_70 = param_1;
    local_20 = param_1;
    piStack_1c = param_2;
    piStack_18 = param_3;
    FUN_08061c28(local_68,(byte *)L"A:\\__journal.nn_",0x24,param_4);
    local_68[0] = CONCAT22(local_68[0]._2_2_,(short)*(undefined4 *)(local_70 + 8) + 0x41);
    lVar6 = FUN_0805f0b4((byte *)local_68,auStack_3c,1);
    bVar5 = (int)lVar6 != 0;
    if (bVar5) {
      uVar1 = FUN_0806156c(local_70,local_38);
      iVar4 = uVar1 + *(int *)(local_70 + 0xb0);
      uVar7 = FUN_08061e90(local_30,*(uint *)(local_70 + 0x54));
      iVar3 = (int)uVar7;
    }
    local_68[0] = (uint)bVar5;
    iVar2 = FUN_0803062c(local_20,&local_74,&local_78);
    if (local_68[0] == 0) {
      if (iVar2 == 0) goto LAB_08058e00;
LAB_08058dba:
      *param_2 = local_74;
      *param_3 = local_78;
      iVar3 = ref_A_journal_nn_0802e378(local_20,*param_2,local_78,extraout_r3);
LAB_08058de0:
      if (iVar3 == 0) goto LAB_08058e00;
    }
    else {
      if (iVar2 == 0) {
        *param_2 = iVar4;
        *param_3 = iVar3;
        iVar3 = FUN_0802e428(local_20,*param_2,iVar3);
        goto LAB_08058de0;
      }
      if ((iVar4 != local_74) || (iVar3 != local_78)) goto LAB_08058dba;
      *param_2 = iVar4;
      *param_3 = iVar3;
    }
    lVar6 = FUN_08030546(local_20,*param_2,*param_3);
    if ((int)lVar6 == 0) {
      *param_2 = 1;
      *param_3 = 0;
      goto LAB_08058e00;
    }
  }
  else {
    *param_2 = *(int *)(local_6c + 0x40);
    *param_3 = *(int *)(local_6c + 0x2c);
  }
  local_40 = 1;
LAB_08058e00:
  *(int *)(local_44 + 4) = local_6c;
  return local_40;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
