# `ref_nand_title_08x_08x_content`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803edd0` |
| Size | `0x36` bytes |
| Kind | regular |
| Source | [`0803edd0_ref_nand_title_08x_08x_content.c`](../../../src/Process9/c/0803edd0_ref_nand_title_08x_08x_content.c) |

## Signature

```c
undefined8 ref_nand_title_08x_08x_content(int param_1,int param_2);
```

## Callers

- `0803ee88 FUN_0803ee88`

## Callees

- `080504d0 FUN_080504d0`
- `080504de FUN_080504de`
- `08056812 FUN_08056812`

## Referenced strings

```
0803ee08 "nand:/title/%08x/%08x/content"
0803ee28 "twln:/title/%08x/%08x/content"
```

## Decompiled body

```c
undefined8 ref_nand_title_08x_08x_content(int param_1,int param_2)

{
  char *pcVar1;
  uint uVar2;
  undefined4 extraout_r3;
  undefined8 uVar3;
  byte abStack_4c [64];
  
  uVar2 = *(uint *)(param_1 + 4);
  if (uVar2 >> 0xe == 0x12) {
    uVar2 = FUN_080504d0(param_1);
    pcVar1 = "twln:/title/%08x/%08x/content";
  }
  else {
    pcVar1 = "nand:/title/%08x/%08x/content";
  }
  FUN_08056812(abStack_4c,0x40,pcVar1,uVar2);
  uVar3 = FUN_080504de(param_2,abStack_4c,0x40,extraout_r3);
  return uVar3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
