# `ref_nand_tmp`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803ee48` |
| Size | `0xe` bytes |
| Kind | wrapper (single call) |
| Source | [`0803ee48_ref_nand_tmp.c`](../../../src/Process9/c/0803ee48_ref_nand_tmp.c) |

## Signature

```c
undefined8 ref_nand_tmp(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `0804122c FUN_0804122c`

## Callees

- `080504de FUN_080504de`

## Referenced strings

```
0803ee58 "nand:/tmp"
```

## Decompiled body

```c
undefined8 ref_nand_tmp(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  undefined8 uVar1;
  
  uVar1 = FUN_080504de(param_2,(byte *)"nand:/tmp",0x40,param_4);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
