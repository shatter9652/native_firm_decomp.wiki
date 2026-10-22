# `FUN_0804becc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804becc` |
| Size | `0x32` bytes |
| Kind | regular |
| Source | [`0804becc_FUN_0804becc.c`](../../../src/Process9/c/0804becc_FUN_0804becc.c) |

## Signature

```c
undefined4 FUN_0804becc(undefined4 param_1,undefined4 *param_2,uint *param_3,int param_4);
```

## Callers

- `080443f4 FUN_080443f4`
- `08045a30 FUN_08045a30`

## Callees

- `0805b530 FUN_0805b530`
- `08061c06 FUN_08061c06`
- `0805b354 wrap_switch8_r3_0805b354`
- `08061be0 FUN_08061be0`
- `0804b6ce FUN_0804b6ce`

## Referenced data

- `0804bf00 undefined4`
- `080e3680 undefined4`
- `0804bf04 undefined4`
- `08095214 undefined4`

## Decompiled body

```c
undefined4 FUN_0804becc(undefined4 param_1,undefined4 *param_2,uint *param_3,int param_4)

{
  undefined4 uVar1;
  uint extraout_r3;
  int iStack_18;
  
  iStack_18 = param_4;
  FUN_08061be0(&iStack_18,DAT_0804bf00);
  FUN_0805b530();
  uVar1 = FUN_0804b6ce(*(undefined4 *)(DAT_0804bf04 + 8),param_3,param_4,extraout_r3);
  *param_2 = uVar1;
  uVar1 = wrap_switch8_r3_0805b354(uVar1);
  FUN_08061c06(&iStack_18);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
