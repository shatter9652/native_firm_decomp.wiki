# `ref_nand_title_08x_08x_content_0_0803ef6c`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803ef6c` |
| Size | `0x142` bytes |
| Kind | regular |
| Source | [`0803ef6c_ref_nand_title_08x_08x_content_0_0803ef6c.c`](../../../src/Process9/c/0803ef6c_ref_nand_title_08x_08x_content_0_0803ef6c.c) |

## Signature

```c
int ref_nand_title_08x_08x_content_0_0803ef6c(int *param_1,int param_2,uint param_3);
```

## Callers

- `0806ee40 FUN_0806ee40`

## Callees

- `080504d0 FUN_080504d0`
- `0805a070 FUN_0805a070`
- `08058376 FUN_08058376`
- `080504de FUN_080504de`
- `0803ed1c ref_nand_title_08x_08x_content_0`
- `0803ee88 FUN_0803ee88`
- `08056812 FUN_08056812`
- `080588dc FUN_080588dc`
- `08059f4c FUN_08059f4c`

## Referenced strings

```
0803f0b0 "card:%d"
0803f0cc "nand:/title/%08x/%08x/content/%08x.app"
0803f0f4 "twln:/title/%08x/%08x/content/%08x.app"
```

## Referenced data

- `0803f0bc undefined4`
- `0803f0b8 undefined4`
- `0809005c undefined *`
- `08090068 undefined4`
- `0809006c undefined4`
- `0803f0c0 undefined4`
- `0803f0c4 undefined4`
- `0803f0c8 undefined4`

## Decompiled body

```c
int ref_nand_title_08x_08x_content_0_0803ef6c(int *param_1,int param_2,uint param_3)

{
  int iVar1;
  int iVar2;
  char *pcVar3;
  undefined4 extraout_r3;
  uint uVar4;
  undefined4 extraout_r3_00;
  undefined4 extraout_r3_01;
  undefined4 uVar5;
  int local_138;
  int *local_134;
  int local_130;
  undefined4 local_12c;
  undefined1 local_128;
  int local_120 [4];
  int local_110 [10];
  byte abStack_e8 [64];
  short asStack_a8 [64];
  undefined4 local_28;
  undefined4 local_24;
  int *piStack_20;
  int local_1c;
  uint local_18;
  
  piStack_20 = param_1;
  local_1c = param_2;
  local_18 = param_3;
  if (*param_1 == 0 && param_1[1] == 0) {
    FUN_08056812(abStack_e8,7,"card:%d",param_3 & 0xffff);
    uVar5 = extraout_r3;
  }
  else {
    iVar1 = ref_nand_title_08x_08x_content_0(param_1,(int)asStack_a8);
    if (iVar1 < 0) {
      return iVar1;
    }
    local_110[2] = 0;
    local_110[1] = 0;
    local_110[3] = 0;
    local_110[4] = 0;
    local_110[0] = *DAT_0803f0b8;
    *(int *)((int)local_110 + *(int *)(local_110[0] + -0x30)) = DAT_0803f0b8[3];
    local_24 = 0;
    local_28 = 0;
    local_110[7] = 0;
    local_110[8] = 0;
    local_110[5] = 0;
    local_110[6] = 0;
    iVar1 = FUN_0805a070((uint *)(local_110 + 1),asStack_a8,1);
    if (iVar1 < 0) {
LAB_0803f042:
      FUN_08059f4c((int)local_110);
      return iVar1;
    }
    local_134 = (int *)0x0;
    local_130 = 0;
    local_12c = 0;
    local_128 = 0;
    iVar1 = DAT_0803f0c0 + DAT_0803f0c4;
    local_12c = FUN_08058376(DAT_0803f0c0);
    local_128 = 1;
    local_134 = local_110;
    local_130 = iVar1;
    iVar1 = FUN_080588dc((int *)&local_134,(int)&local_18,1,(int)local_120);
    if (((uint)param_1[1] >> 0xe == 0x12) && (iVar1 == DAT_0803f0c8)) {
      iVar2 = FUN_0803ee88((int)param_1,&local_138);
      if (iVar2 == 0) goto LAB_0803f042;
    }
    else {
      if (iVar1 < 0) {
        FUN_08059f4c((int)local_110);
        return iVar1;
      }
      local_138 = local_120[0];
    }
    uVar4 = param_1[1];
    if (uVar4 >> 0xe == 0x12) {
      uVar4 = FUN_080504d0((int)param_1);
      pcVar3 = "twln:/title/%08x/%08x/content/%08x.app";
    }
    else {
      pcVar3 = "nand:/title/%08x/%08x/content/%08x.app";
    }
    FUN_08056812(abStack_e8,0x40,pcVar3,uVar4);
    FUN_080504de(local_1c,abStack_e8,0x40,extraout_r3_00);
    FUN_08059f4c((int)local_110);
    uVar5 = extraout_r3_01;
  }
  FUN_080504de(local_1c,abStack_e8,0x40,uVar5);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
