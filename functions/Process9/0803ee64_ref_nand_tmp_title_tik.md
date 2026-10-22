# `ref_nand_tmp_title_tik`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803ee64` |
| Size | `0xe` bytes |
| Kind | wrapper (single call) |
| Source | [`0803ee64_ref_nand_tmp_title_tik.c`](../../../src/Process9/c/0803ee64_ref_nand_tmp_title_tik.c) |

## Signature

```c
undefined8 ref_nand_tmp_title_tik(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `080413f4 FUN_080413f4`

## Callees

- `080504de FUN_080504de`

## Referenced strings

```
0803ee74 "nand:/tmp/title.tik"
```

## Decompiled body

```c
undefined8
ref_nand_tmp_title_tik(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  undefined8 uVar1;
  
  uVar1 = FUN_080504de(param_2,(byte *)"nand:/tmp/title.tik",0x40,param_4);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
