# `ref_A_journal_nn_0802d9f4`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802d9f4` |
| Size | `0xa8` bytes |
| Kind | regular |
| Source | [`0802d9f4_ref_A_journal_nn_0802d9f4.c`](../../../src/Process9/c/0802d9f4_ref_A_journal_nn_0802d9f4.c) |

## Signature

```c
void ref_A_journal_nn_0802d9f4(uint param_1);
```

## Callers

- `08058754 FUN_08058754`
- `0802d2f0 FUN_0802d2f0`

## Callees

- `08061c28 FUN_08061c28`
- `080305a8 FUN_080305a8`
- `0806110e thunk_FUN_0806110e`
- `08031720 FUN_08031720`
- `08058f10 FUN_08058f10`
- `08058eee FUN_08058eee`
- `0806156c FUN_0806156c`
- `08058d0c ref_A_journal_nn_08058d0c`
- `08059918 FUN_08059918`

## Referenced strings

```
0802da9c "A:\__journal.nn_"
```

## Decompiled body

```c
void ref_A_journal_nn_0802d9f4(uint param_1)

{
  uint uVar1;
  undefined4 *puVar2;
  undefined1 *puVar3;
  int iVar4;
  undefined4 extraout_r2;
  undefined4 extraout_r2_00;
  undefined4 uVar5;
  undefined4 extraout_r3;
  undefined4 extraout_r3_00;
  uint extraout_r3_01;
  uint extraout_r3_02;
  uint uVar6;
  int local_50;
  uint local_4c;
  int local_48;
  short local_40 [22];
  
  uVar1 = FUN_0806156c(param_1,*(uint *)(param_1 + 0x38));
  local_48 = uVar1 + *(int *)(param_1 + 0xb0);
  FUN_08061c28((undefined4 *)local_40,(byte *)L"A:\\__journal.nn_",0x24,extraout_r3);
  local_40[0] = (short)*(undefined4 *)(param_1 + 8) + 0x41;
  puVar2 = (undefined4 *)FUN_08058eee(param_1);
  if (puVar2 != (undefined4 *)0x0) {
    puVar3 = (undefined1 *)puVar2[9];
    thunk_FUN_0806110e(puVar3,0xff,*(int *)(param_1 + 0x54));
    *(undefined4 *)(param_1 + 0xc4) = 0;
    iVar4 = ref_A_journal_nn_08058d0c(param_1,&local_50,(int *)&local_4c,extraout_r3_00);
    uVar5 = extraout_r2;
    uVar1 = extraout_r3_01;
    if (((iVar4 != 0) && (local_50 != 0)) && (local_4c != 0)) {
      for (uVar6 = 0; uVar6 < local_4c; uVar6 = uVar6 + 1) {
        FUN_08059918(param_1,local_50 + uVar6,(int)puVar3,1,1,0);
        uVar5 = extraout_r2_00;
        uVar1 = extraout_r3_02;
      }
    }
    FUN_080305a8(param_1,0,uVar5,uVar1);
    FUN_08059918(param_1,local_48,(int)puVar3,1,1,0);
    FUN_08031720((byte *)local_40,1);
    FUN_08058f10(puVar2);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
