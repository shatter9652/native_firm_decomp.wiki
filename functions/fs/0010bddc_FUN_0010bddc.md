# `FUN_0010bddc`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0010bddc` |
| Size | `0x46` bytes |
| Kind | regular |
| Source | [`0010bddc_FUN_0010bddc.c`](../../../src/fs/c/0010bddc_FUN_0010bddc.c) |

## Signature

```c
undefined4 FUN_0010bddc(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5,undefined4 param_6,undefined4 param_7,undefined4 param_8,undefined4 param_9);
```

## Callers

- `001265fc FUN_001265fc`

## Callees

- `0011dfec FUN_0011dfec`
- `0011dfb8 FUN_0011dfb8`

## Referenced data

- `0010be24 undefined4`

## Decompiled body

```c
undefined4
FUN_0010bddc(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,
            undefined4 param_5,undefined4 param_6,undefined4 param_7,undefined4 param_8,
            undefined4 param_9)

{
  undefined4 uVar1;
  undefined1 auStack_38 [12];
  int *local_2c;
  undefined4 uStack_24;
  undefined4 local_20;
  undefined4 uStack_1c;
  undefined4 uStack_18;
  
  uStack_24 = param_1;
  local_20 = param_2;
  uStack_1c = param_3;
  uStack_18 = param_4;
  FUN_0011dfec(auStack_38,param_1,param_3,param_4,param_9,0);
  uVar1 = DAT_0010be24;
  if (local_2c != (int *)0x0) {
    uVar1 = (**(code **)(*local_2c + 0x34))(local_2c,local_20,param_5,param_6,param_7,param_8);
  }
  FUN_0011dfb8(auStack_38);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
