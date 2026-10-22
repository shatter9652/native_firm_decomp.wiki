# `ref_CON_PRN_NUL_AUX_LPT1_LPT2_LP`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08054c98` |
| Size | `0x24` bytes |
| Kind | wrapper (single call) |
| Source | [`08054c98_ref_CON_PRN_NUL_AUX_LPT1_LPT2_LP.c`](../../../src/Process9/c/08054c98_ref_CON_PRN_NUL_AUX_LPT1_LPT2_LP.c) |

## Signature

```c
undefined4 ref_CON_PRN_NUL_AUX_LPT1_LPT2_LP(char *param_1);
```

## Callers

- `080386f8 FUN_080386f8`
- `0803a52e FUN_0803a52e`
- `08038d50 FUN_08038d50`

## Callees

- `0803a2a4 FUN_0803a2a4`

## Referenced strings

```
0809354c "CON,PRN,NUL,AUX,LPT1,LPT2,LPT3,LPT4,COM1,COM2,COM3,COM4"
08093584 "con,prn,nul,aux,lpt1,lpt2,lpt3,lpt4,com1,com2,com3,com4"
```

## Referenced data

- `08054cbc undefined4`
- `08095570 undefined4`
- `08054cc0 undefined4`
- `08095574 undefined4`

## Decompiled body

```c
undefined4 ref_CON_PRN_NUL_AUX_LPT1_LPT2_LP(char *param_1)

{
  int iVar1;
  undefined4 uVar2;
  
  iVar1 = FUN_0803a2a4((char *)*DAT_08054cbc,param_1);
  if ((iVar1 != 0) || (iVar1 = FUN_0803a2a4((char *)*DAT_08054cc0,param_1), uVar2 = 0, iVar1 != 0))
  {
    uVar2 = 1;
  }
  return uVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
