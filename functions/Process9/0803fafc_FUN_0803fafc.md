# `FUN_0803fafc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803fafc` |
| Size | `0xaa` bytes |
| Kind | regular |
| Source | [`0803fafc_FUN_0803fafc.c`](../../../src/Process9/c/0803fafc_FUN_0803fafc.c) |

## Signature

```c
int FUN_0803fafc(int *param_1,int *param_2,int param_3,int param_4,int param_5,undefined4 param_6,int param_7,int param_8);
```

## Callers

- `08081c84 FUN_08081c84`
- `08081c2c FUN_08081c2c`

## Callees

- `0802c748 FUN_0802c748`
- `0802c680 FUN_0802c680`
- `08059fda FUN_08059fda`

## Referenced data

- `0803fba8 undefined4`
- `0803fbac undefined4`
- `0803fbb0 undefined4`
- `0803fbb4 undefined4`

## Decompiled body

```c
int FUN_0803fafc(int *param_1,int *param_2,int param_3,int param_4,int param_5,undefined4 param_6,
                int param_7,int param_8)

{
  int iVar1;
  int iVar2;
  int local_34;
  int local_30;
  int local_2c;
  char local_28 [4];
  int *piStack_24;
  int *piStack_20;
  int iStack_1c;
  int local_18;
  
  iVar2 = DAT_0803fba8;
  if ((param_3 == 1) || (iVar1 = DAT_0803fbb0, param_5 != 1)) {
    local_28[0] = '\0';
    piStack_24 = param_1;
    piStack_20 = param_2;
    iStack_1c = param_3;
    local_18 = param_4;
    iVar1 = FUN_08059fda((int *)(*param_1 + DAT_0803fba8),local_28,param_5,param_6);
    if ((-1 < iVar1) &&
       ((iVar1 = DAT_0803fbb4, local_28[0] != '\0' &&
        (iVar1 = FUN_0802c748((int *)(*param_1 + iVar2),(int)param_2,param_5,param_6,3), -1 < iVar1)
        ))) {
      local_30 = 0;
      local_2c = 0;
      iVar1 = (**(code **)(*param_2 + 0x10))(param_2,&local_30);
      iVar2 = DAT_0803fbac;
      if ((-1 < iVar1) &&
         (((iVar1 = iVar2, local_30 == param_7 && local_2c == param_8 &&
           (iVar2 = FUN_0802c680(param_1,param_2,&local_34,param_3,local_18), -1 < iVar2)) &&
          (local_34 == 0)))) {
        iVar1 = 0;
      }
    }
  }
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
