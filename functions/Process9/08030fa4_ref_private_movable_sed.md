# `ref_private_movable_sed`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08030fa4` |
| Size | `0x4a` bytes |
| Kind | regular |
| Source | [`08030fa4_ref_private_movable_sed.c`](../../../src/Process9/c/08030fa4_ref_private_movable_sed.c) |

## Signature

```c
undefined4 ref_private_movable_sed(int *param_1,int param_2,undefined4 param_3);
```

## Callers

- `0805f3c0 FUN_0805f3c0`
- `0805e12c FUN_0805e12c`

## Callees

- `08031020 FUN_08031020`
- `08061b1c FUN_08061b1c`
- `08061cc8 FUN_08061cc8`
- `08061b7c FUN_08061b7c`
- `08061a30 FUN_08061a30`
- `08061b48 FUN_08061b48`

## Referenced strings

```
08030ff4 "/private/movable.sed"
```

## Decompiled body

```c
undefined4 ref_private_movable_sed(int *param_1,int param_2,undefined4 param_3)

{
  undefined4 *puVar1;
  undefined4 uVar2;
  int *in_stack_ffffffd8;
  int local_20;
  undefined4 auStack_1c [3];
  
  FUN_08061a30(&local_20,"");
  FUN_08061b48((undefined4 *)&stack0xffffffd8,&local_20);
  FUN_08061b1c((int *)(*in_stack_ffffffd8 + 4),L"/private/movable.sed");
  puVar1 = FUN_08061b7c(auStack_1c,*(short **)(local_20 + 4));
  uVar2 = FUN_08031020(param_2,*param_1,param_1[1],param_1[2],puVar1,param_3);
  FUN_08061cc8(&local_20);
  return uVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
