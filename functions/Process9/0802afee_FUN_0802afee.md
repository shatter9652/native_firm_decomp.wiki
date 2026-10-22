# `FUN_0802afee`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802afee` |
| Size | `0x32` bytes |
| Kind | wrapper (single call) |
| Source | [`0802afee_FUN_0802afee.c`](../../../src/Process9/c/0802afee_FUN_0802afee.c) |

## Signature

```c
undefined8 FUN_0802afee(int param_1,undefined1 param_2,int *param_3,undefined4 param_4,uint param_5,int param_6,uint param_7,int param_8);
```

## Callers

- `08081c84 FUN_08081c84`
- `0805a4cc FUN_0805a4cc`

## Callees

- `0802dec2 FUN_0802dec2`

## Decompiled body

```c
undefined8
FUN_0802afee(int param_1,undefined1 param_2,int *param_3,undefined4 param_4,uint param_5,int param_6
            ,uint param_7,int param_8)

{
  uint uVar1;
  
  *(undefined1 *)(param_1 + 0x118) = param_2;
  *(int **)(param_1 + 0x114) = param_3;
  uVar1 = FUN_0802dec2(param_1 + 8,param_3,param_5,param_6,param_7,param_8);
  if ((-1 < (int)uVar1) &&
     (uVar1 = (**(code **)(**(int **)(param_1 + 0x114) + 0x24))(), -1 < (int)uVar1)) {
    uVar1 = 0;
  }
  return CONCAT44(param_7,uVar1);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
