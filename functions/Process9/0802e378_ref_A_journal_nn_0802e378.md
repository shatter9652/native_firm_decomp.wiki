# `ref_A_journal_nn_0802e378`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802e378` |
| Size | `0x86` bytes |
| Kind | regular |
| Source | [`0802e378_ref_A_journal_nn_0802e378.c`](../../../src/Process9/c/0802e378_ref_A_journal_nn_0802e378.c) |

## Signature

```c
undefined4 ref_A_journal_nn_0802e378(int param_1,int param_2,int param_3,undefined4 param_4);
```

## Callers

- `0802c3b8 ref_A_journal_nn`
- `08058d0c ref_A_journal_nn_08058d0c`

## Callees

- `08058e9c FUN_08058e9c`
- `08061c28 FUN_08061c28`
- `0803167c FUN_0803167c`
- `08031720 FUN_08031720`
- `0803324a FUN_0803324a`
- `0805f0b4 FUN_0805f0b4`
- `0803052a FUN_0803052a`
- `0805f158 FUN_0805f158`

## Referenced strings

```
0802e400 "A:\__journal.nn_"
```

## Referenced data

- `0802e424 undefined4`

## Decompiled body

```c
undefined4 ref_A_journal_nn_0802e378(int param_1,int param_2,int param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 uVar2;
  uint uVar3;
  longlong lVar4;
  undefined1 local_50 [4];
  uint local_4c;
  int local_44;
  short local_38 [20];
  
  FUN_08061c28((undefined4 *)local_38,(byte *)L"A:\\__journal.nn_",0x24,param_4);
  local_38[0] = (short)*(undefined4 *)(param_1 + 8) + 0x41;
  iVar1 = FUN_0803052a((byte *)local_38);
  if (iVar1 != 0) {
    FUN_08031720((byte *)local_38,1);
  }
  iVar1 = FUN_0803324a((byte *)local_38,DAT_0802e424,0x80,1);
  if ((iVar1 < 0) || (iVar1 = FUN_0805f158(iVar1), iVar1 < 0)) {
    uVar2 = 0;
  }
  else {
    uVar3 = FUN_08058e9c(param_1,param_2 - *(int *)(param_1 + 0xb0));
    lVar4 = FUN_0805f0b4((byte *)local_38,local_50,1);
    uVar2 = 0;
    if ((int)lVar4 != 0) {
      local_50[0] = 6;
      local_44 = param_3 * *(int *)(param_1 + 0x54);
      local_4c = uVar3;
      lVar4 = FUN_0803167c((byte *)local_38,local_50,1);
      uVar2 = 0;
      if ((int)lVar4 != 0) {
        uVar2 = 1;
      }
    }
  }
  return uVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
