# `FUN_0807bafa`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0807bafa` |
| Size | `0x18` bytes |
| Kind | wrapper (single call) |
| Source | [`0807bafa_FUN_0807bafa.c`](../../../src/Process9/c/0807bafa_FUN_0807bafa.c) |

## Signature

```c
ulonglong FUN_0807bafa(undefined4 *param_1,uint *param_2,undefined4 *param_3);
```

## Callers

- `08084488 FUN_08084488`

## Callees

- `08061dbc FUN_08061dbc`

## Decompiled body

```c
ulonglong FUN_0807bafa(undefined4 *param_1,uint *param_2,undefined4 *param_3)

{
  ulonglong uVar1;
  
  uVar1 = FUN_08061dbc(param_2,(uint *)*param_1,8,(uint)param_1);
  *param_3 = 8;
  return uVar1 & 0xffffffff00000000;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
