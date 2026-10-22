# `ref_A_journal_nn_08079f34`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08079f34` |
| Size | `0x3e` bytes |
| Kind | regular |
| Source | [`08079f34_ref_A_journal_nn_08079f34.c`](../../../src/Process9/c/08079f34_ref_A_journal_nn_08079f34.c) |

## Signature

```c
undefined8 ref_A_journal_nn_08079f34(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `080508f4 wrap_A_journal_nn_08079f34`

## Callees

- `0803af64 FUN_0803af64`
- `08061c28 FUN_08061c28`

## Referenced strings

```
08079f74 "A:\__journal.nn_"
```

## Decompiled body

```c
undefined8
ref_A_journal_nn_08079f34(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  uint uVar1;
  undefined4 uVar2;
  uint uVar3;
  int iVar4;
  undefined8 uVar5;
  undefined4 uStack_38;
  ushort local_32 [15];
  
  uVar5 = FUN_08061c28(&uStack_38,(byte *)L"A:\\__journal.nn_",0x24,param_4);
  uVar3 = (uint)((ulonglong)uVar5 >> 0x20);
  iVar4 = 0;
  while( true ) {
    uVar1 = (uint)*(ushort *)(param_1 + iVar4 * 2);
    if (uVar1 == 0) break;
    uVar1 = FUN_0803af64(uVar1);
    uVar3 = (uint)local_32[iVar4];
    if (uVar1 != uVar3) goto LAB_08079f68;
    iVar4 = iVar4 + 1;
  }
  if (local_32[iVar4] == 0) {
    uVar2 = 1;
  }
  else {
LAB_08079f68:
    uVar2 = 0;
  }
  return CONCAT44(uVar3,uVar2);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
