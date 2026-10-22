# `FUN_0803cffe`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803cffe` |
| Size | `0x2a` bytes |
| Kind | wrapper (single call) |
| Source | [`0803cffe_FUN_0803cffe.c`](../../../src/Process9/c/0803cffe_FUN_0803cffe.c) |

## Signature

```c
undefined8 FUN_0803cffe(uint *param_1,uint *param_2,int *param_3,uint param_4);
```

## Callers

- `0803d25c FUN_0803d25c`

## Callees

- `08061dbc FUN_08061dbc`

## Decompiled body

```c
undefined8 FUN_0803cffe(uint *param_1,uint *param_2,int *param_3,uint param_4)

{
  undefined8 uVar1;
  
  if ((param_3 == (int *)0x0) && (param_2 != (uint *)0x0)) {
    uVar1 = FUN_08061dbc(param_1,param_2,param_4,param_4);
    return uVar1;
  }
  if (((uint)param_3 & 1) != 0) {
    param_3 = (int *)0x0;
  }
  uVar1 = (**(code **)(*param_3 + 0x20))(param_3,param_2,param_1);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
