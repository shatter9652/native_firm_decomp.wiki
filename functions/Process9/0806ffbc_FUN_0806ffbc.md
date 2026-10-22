# `FUN_0806ffbc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0806ffbc` |
| Size | `0x4c` bytes |
| Kind | regular |
| Source | [`0806ffbc_FUN_0806ffbc.c`](../../../src/Process9/c/0806ffbc_FUN_0806ffbc.c) |

## Signature

```c
uint FUN_0806ffbc(int param_1,undefined4 param_2,int param_3,int param_4,undefined4 param_5,undefined4 param_6,undefined4 param_7,int param_8,int param_9);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `0805e1f0 FUN_0805e1f0`
- `0805c604 FUN_0805c604`

## Referenced data

- `08070008 undefined4`

## Decompiled body

```c
uint FUN_0806ffbc(int param_1,undefined4 param_2,int param_3,int param_4,undefined4 param_5,
                 undefined4 param_6,undefined4 param_7,int param_8,int param_9)

{
  int iVar1;
  uint uVar2;
  longlong lVar3;
  
  uVar2 = DAT_08070008;
  if (param_3 == 0 && param_4 == 0) {
    iVar1 = param_1 + 0x10;
    lVar3 = FUN_0805c604(iVar1,*(uint *)(param_1 + 0xac));
    uVar2 = DAT_08070008;
    if ((int)lVar3 == param_9 && (int)((ulonglong)lVar3 >> 0x20) == 0) {
      lVar3 = FUN_0805c604(iVar1,*(uint *)(param_1 + 0xa8));
      lVar3 = lVar3 + CONCAT44(param_4,param_3);
      uVar2 = FUN_0805e1f0(param_1,param_5,param_7,param_8,(int)lVar3,
                           (int)((ulonglong)lVar3 >> 0x20),param_9);
    }
  }
  return uVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
