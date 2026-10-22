# `FUN_0010edce`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0010edce` |
| Size | `0x42` bytes |
| Kind | leaf |
| Source | [`0010edce_FUN_0010edce.c`](../../../src/fs/c/0010edce_FUN_0010edce.c) |

## Signature

```c
void FUN_0010edce(undefined4 param_1,int *param_2);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_0010edce(undefined4 param_1,int *param_2)

{
  int iVar1;
  undefined4 uVar2;
  int *piVar3;
  
  iVar1 = (**(code **)(*param_2 + 0x3c))(param_2);
  if (iVar1 != 0) {
    if (param_2 != (int *)0x0) {
      (**(code **)(*param_2 + 4))(param_2);
    }
    return;
  }
  uVar2 = (**(code **)(*param_2 + 0x40))(param_2);
  piVar3 = (int *)param_2[7];
  if (param_2 != (int *)0x0) {
    (**(code **)(*param_2 + 4))(param_2);
  }
  (**(code **)(*piVar3 + 0x10))(piVar3,uVar2);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
