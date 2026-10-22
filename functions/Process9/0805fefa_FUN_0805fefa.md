# `FUN_0805fefa`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805fefa` |
| Size | `0x2c` bytes |
| Kind | regular |
| Source | [`0805fefa_FUN_0805fefa.c`](../../../src/Process9/c/0805fefa_FUN_0805fefa.c) |

## Signature

```c
undefined4 * FUN_0805fefa(undefined4 *param_1,int param_2,uint param_3,undefined4 param_4);
```

## Callers

- `0802d048 FUN_0802d048`
- `08075fc0 FUN_08075fc0`
- `0807602c FUN_0807602c`
- `08076274 FUN_08076274`
- `0802a28c FUN_0802a28c`
- `08075f54 FUN_08075f54`
- `0807613c FUN_0807613c`
- `080760f4 FUN_080760f4`
- `08032304 FUN_08032304`
- `08076530 FUN_08076530`
- `08075f14 FUN_08075f14`
- `0802a35c FUN_0802a35c`

## Callees

- `0802c608 FUN_0802c608`
- `0802d484 FUN_0802d484`

## Decompiled body

```c
undefined4 * FUN_0805fefa(undefined4 *param_1,int param_2,uint param_3,undefined4 param_4)

{
  int *piVar1;
  longlong lVar2;
  
  piVar1 = FUN_0802d484((int *)(param_2 + 0x140),param_3,param_4);
  lVar2 = FUN_0802c608(piVar1,param_3,param_4);
  if ((int)lVar2 == 0) {
    piVar1 = (int *)0x0;
  }
  *param_1 = piVar1;
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
