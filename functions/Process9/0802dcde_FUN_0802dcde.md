# `FUN_0802dcde`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802dcde` |
| Size | `0x74` bytes |
| Kind | wrapper (single call) |
| Source | [`0802dcde_FUN_0802dcde.c`](../../../src/Process9/c/0802dcde_FUN_0802dcde.c) |

## Signature

```c
longlong FUN_0802dcde(undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5,undefined4 param_6,uint param_7,undefined4 param_8,int param_9,undefined4 param_10,undefined4 param_11,undefined4 param_12,undefined4 param_13,undefined4 param_14,undefined4 param_15,uint param_16,int param_17);
```

## Callers

- `0805a874 FUN_0805a874`

## Callees

- `0802f96a FUN_0802f96a`

## Decompiled body

```c
longlong FUN_0802dcde(undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,
                     undefined4 param_5,undefined4 param_6,uint param_7,undefined4 param_8,
                     int param_9,undefined4 param_10,undefined4 param_11,undefined4 param_12,
                     undefined4 param_13,undefined4 param_14,undefined4 param_15,uint param_16,
                     int param_17)

{
  longlong lVar1;
  
  lVar1 = FUN_0802f96a(param_1,param_2,param_3,param_4,param_5,param_6,param_7,param_8,param_9 + 1);
  if (-1 < (int)lVar1) {
    param_1[0xb] = param_10;
    param_1[9] = param_12;
    param_1[8] = param_11;
    param_1[10] = param_13;
    param_1[0xf] = param_14;
    param_1[0xc] = param_15;
    param_1[0xd] = param_16;
    param_1[0xe] = param_17 + 1;
    lVar1 = (ulonglong)param_16 << 0x20;
  }
  return lVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
