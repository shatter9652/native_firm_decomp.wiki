# `FUN_0803fcac`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803fcac` |
| Size | `0x66` bytes |
| Kind | wrapper (single call) |
| Source | [`0803fcac_FUN_0803fcac.c`](../../../src/Process9/c/0803fcac_FUN_0803fcac.c) |

## Signature

```c
int FUN_0803fcac(int *param_1,undefined4 param_2,undefined1 *param_3);
```

## Callers

- `0803fbb8 FUN_0803fbb8`
- `0803f8d0 FUN_0803f8d0`

## Callees

- `08059fda FUN_08059fda`

## Referenced data

- `0803fd14 undefined4`
- `0803fd18 undefined4`

## Decompiled body

```c
int FUN_0803fcac(int *param_1,undefined4 param_2,undefined1 *param_3)

{
  int iVar1;
  int iVar2;
  byte local_30 [4];
  byte local_2c [4];
  undefined4 local_28 [2];
  int *piStack_20;
  undefined4 local_1c;
  undefined1 *puStack_18;
  
  iVar1 = DAT_0803fd14;
  local_30[0] = 1;
  local_2c[0] = 1;
  local_28[0] = 3;
  piStack_20 = param_1;
  local_1c = param_2;
  puStack_18 = param_3;
  iVar2 = FUN_08059fda((int *)(*param_1 + DAT_0803fd14),local_30,param_2,local_28);
  if (-1 < iVar2) {
    local_28[0] = 2;
    iVar2 = FUN_08059fda((int *)(*param_1 + iVar1),local_2c,local_1c,local_28);
    if (-1 < iVar2) {
      if ((local_30[0] & local_2c[0]) == 0) {
        iVar2 = DAT_0803fd18;
        if (local_30[0] == 0 && local_2c[0] == 0) {
          *param_3 = 0;
          iVar2 = 0;
        }
      }
      else {
        *param_3 = 1;
        iVar2 = 0;
      }
    }
  }
  return iVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
