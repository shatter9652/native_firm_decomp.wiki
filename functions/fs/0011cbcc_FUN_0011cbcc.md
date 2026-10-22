# `FUN_0011cbcc`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011cbcc` |
| Size | `0x54` bytes |
| Kind | regular |
| Source | [`0011cbcc_FUN_0011cbcc.c`](../../../src/fs/c/0011cbcc_FUN_0011cbcc.c) |

## Signature

```c
int FUN_0011cbcc(undefined4 *param_1);
```

## Callers

- `0011b482 FUN_0011b482`
- `0011c6c4 FUN_0011c6c4`

## Callees

- `0011cb68 FUN_0011cb68`
- `0011d41c FUN_0011d41c`
- `00102a0c FUN_00102a0c`
- `0011cb46 FUN_0011cb46`

## Referenced data

- `0011cc20 undefined4`
- `00134710 undefined *`
- `0011cc24 undefined4`
- `0011cc28 undefined4`
- `0011cc2c undefined4`

## Decompiled body

```c
int FUN_0011cbcc(undefined4 *param_1)

{
  int iVar1;
  
  *param_1 = DAT_0011cc20;
  FUN_0011cb68(param_1);
  iVar1 = FUN_00102a0c(param_1 + 0xaa);
  iVar1 = FUN_0011d41c(iVar1 + -0x18);
  FUN_0011cb46(iVar1 + -0x60,DAT_0011cc24,0x18,4);
  FUN_0011cb46(iVar1 + -0x1c0,DAT_0011cc28,0x58,4);
  FUN_0011cb46(iVar1 + -0x28c,DAT_0011cc2c,0x44,3);
  return iVar1 + -0x290;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
