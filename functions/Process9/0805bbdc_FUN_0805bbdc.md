# `FUN_0805bbdc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805bbdc` |
| Size | `0x54` bytes |
| Kind | regular |
| Source | [`0805bbdc_FUN_0805bbdc.c`](../../../src/Process9/c/0805bbdc_FUN_0805bbdc.c) |

## Signature

```c
void FUN_0805bbdc(uint param_1,undefined4 param_2,uint param_3,int param_4,undefined4 param_5,undefined4 param_6,undefined4 param_7,int param_8,uint param_9,uint param_10);
```

## Callers

- `08030b6c FUN_08030b6c`
- `0806eee2 FUN_0806eee2`

## Callees

- `0805c1f4 FUN_0805c1f4`
- `0805c0ec FUN_0805c0ec`
- `0805c604 FUN_0805c604`

## Decompiled body

```c
void FUN_0805bbdc(uint param_1,undefined4 param_2,uint param_3,int param_4,undefined4 param_5,
                 undefined4 param_6,undefined4 param_7,int param_8,uint param_9,uint param_10)

{
  int iVar1;
  longlong lVar2;
  longlong lVar3;
  undefined4 in_stack_ffffff94;
  uint auStack_54 [11];
  uint uStack_28;
  undefined4 uStack_24;
  uint local_20;
  int local_1c;
  
  uStack_28 = param_1;
  uStack_24 = param_2;
  local_20 = param_3;
  local_1c = param_4;
  FUN_0805c0ec(param_1,auStack_54,2,param_10);
  iVar1 = param_1 + 0x10;
  lVar2 = FUN_0805c604(iVar1,*(uint *)(param_1 + 0xb4));
  lVar3 = FUN_0805c604(iVar1,*(uint *)(param_1 + 0xb0));
  FUN_0805c1f4(param_1,param_5,param_7,param_8,local_20,local_1c,param_9,in_stack_ffffff94,
               (uint)lVar3,(int)((ulonglong)lVar3 >> 0x20),(uint)lVar2,
               (int)((ulonglong)lVar2 >> 0x20),auStack_54);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
