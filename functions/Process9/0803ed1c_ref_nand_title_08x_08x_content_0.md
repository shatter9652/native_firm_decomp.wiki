# `ref_nand_title_08x_08x_content_0`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803ed1c` |
| Size | `0x5e` bytes |
| Kind | regular |
| Source | [`0803ed1c_ref_nand_title_08x_08x_content_0.c`](../../../src/Process9/c/0803ed1c_ref_nand_title_08x_08x_content_0.c) |

## Signature

```c
int ref_nand_title_08x_08x_content_0(undefined4 *param_1,int param_2);
```

## Callers

- `0803ef6c ref_nand_title_08x_08x_content_0_0803ef6c`

## Callees

- `080504d0 FUN_080504d0`
- `080504de FUN_080504de`
- `08057f64 FUN_08057f64`
- `08056812 FUN_08056812`

## Referenced strings

```
0803ed80 "nand:/title/%08x/%08x/content/%08x.tmd"
0803eda8 "twln:/title/%08x/%08x/content/%08x.tmd"
```

## Referenced data

- `0803ed7c undefined4`

## Decompiled body

```c
int ref_nand_title_08x_08x_content_0(undefined4 *param_1,int param_2)

{
  int *piVar1;
  int iVar2;
  char *pcVar3;
  uint uVar4;
  undefined4 extraout_r3;
  undefined1 auStack_d8 [136];
  byte abStack_50 [64];
  
  piVar1 = FUN_08057f64(DAT_0803ed7c,3);
  iVar2 = (**(code **)(*piVar1 + 0x18))(piVar1,auStack_d8,*param_1,param_1[1]);
  if (-1 < iVar2) {
    uVar4 = param_1[1];
    if (uVar4 >> 0xe == 0x12) {
      uVar4 = FUN_080504d0((int)param_1);
      pcVar3 = "twln:/title/%08x/%08x/content/%08x.tmd";
    }
    else {
      pcVar3 = "nand:/title/%08x/%08x/content/%08x.tmd";
    }
    FUN_08056812(abStack_50,0x40,pcVar3,uVar4);
    FUN_080504de(param_2,abStack_50,0x40,extraout_r3);
    iVar2 = 0;
  }
  return iVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
