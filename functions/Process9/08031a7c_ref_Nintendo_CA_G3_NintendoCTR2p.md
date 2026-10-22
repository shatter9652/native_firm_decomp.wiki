# `ref_Nintendo_CA_G3_NintendoCTR2p`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08031a7c` |
| Size | `0xd2` bytes |
| Kind | regular |
| Source | [`08031a7c_ref_Nintendo_CA_G3_NintendoCTR2p.c`](../../../src/Process9/c/08031a7c_ref_Nintendo_CA_G3_NintendoCTR2p.c) |

## Signature

```c
void ref_Nintendo_CA_G3_NintendoCTR2p(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `08030874 FUN_08030874`

## Callees

- `0805ab24 FUN_0805ab24`
- `08061dbc FUN_08061dbc`
- `0805a5a4 FUN_0805a5a4`
- `08061d68 FUN_08061d68`
- `08061c28 FUN_08061c28`
- `080337c4 FUN_080337c4`

## Referenced strings

```
080956a0 "Nintendo CA - G3_NintendoCTR2dev"
08031b54 "Nintendo CA - G3_NintendoCTR2dev"
08031b78 "Nintendo CA - G3_NintendoCTR2prod"
080956e4 "CT00000015-01"
08031b9c "CT%08X-%02X"
```

## Referenced data

- `08031b50 undefined4`
- `080955b4 undefined4`
- `080955a0 undefined1`
- `08095724 undefined4`

## Decompiled body

```c
void ref_Nintendo_CA_G3_NintendoCTR2p
               (undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  int iVar2;
  int iVar3;
  undefined4 *puVar4;
  uint extraout_r3;
  undefined4 extraout_r3_00;
  undefined4 extraout_r3_01;
  undefined1 *puVar5;
  undefined4 uStack_94;
  undefined4 local_90;
  byte local_7c;
  char local_7b;
  uint local_74;
  uint auStack_6e [7];
  byte abStack_50 [64];
  
  iVar1 = DAT_08031b50;
  FUN_080337c4(&uStack_94,param_2,param_3,param_4);
  iVar2 = DAT_08031b50;
  iVar3 = 0;
  do {
    iVar3 = iVar3 + 1;
  } while (iVar3 < 5);
  puVar5 = (undefined1 *)(DAT_08031b50 + -0x80);
  *(undefined4 *)(DAT_08031b50 + -0x6c) = local_90;
  FUN_08061dbc((uint *)(iVar2 + -0x3c),auStack_6e,0x1e,extraout_r3);
  FUN_08061c28((undefined4 *)(iVar1 + 4),abStack_50,0x3c,extraout_r3_00);
  puVar4 = (undefined4 *)(iVar1 + 0x80);
  FUN_08061d68(puVar4,0x40);
  if (local_7b == '\0') {
    FUN_08061c28(puVar4,(byte *)"Nintendo CA - G3_NintendoCTR2prod",0x22,extraout_r3_01);
    *puVar5 = 1;
  }
  else {
    FUN_08061c28(puVar4,(byte *)"Nintendo CA - G3_NintendoCTR2dev",0x21,extraout_r3_01);
  }
  FUN_08061d68((undefined4 *)(iVar1 + 0xc4),0x40);
  FUN_0805a5a4((undefined1 *)(iVar1 + 0xc4),0x40,"CT%08X-%02X",*(uint *)(iVar2 + -0x6c));
  if (local_7c < 5) {
    *(uint *)(iVar1 + 0x104) = local_74;
  }
  else {
    *(uint *)(iVar1 + 0x104) =
         local_74 << 0x18 | (local_74 & 0xff00) << 8 | (local_74 & 0xff0000) >> 8 | local_74 >> 0x18
    ;
  }
  FUN_0805ab24((undefined1 *)(DAT_08031b50 + -0x3c),(undefined4 *)(iVar1 + 0x108));
  FUN_08061d68(&uStack_94,0x80);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
