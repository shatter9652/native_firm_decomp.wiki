# `ref_fs_LDR`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `140004a4` |
| Size | `0x8c` bytes |
| Kind | regular |
| Source | [`140004a4_ref_fs_LDR.c`](../../../src/loader/c/140004a4_ref_fs_LDR.c) |

## Signature

```c
void ref_fs_LDR(void);
```

## Callers

- `14000054 ref_Loader`

## Callees

- `14001adc FUN_14001adc`
- `140009bc FUN_140009bc`
- `14000958 FUN_14000958`
- `1400092c FUN_1400092c`
- `14001d00 Break`
- `14000988 wrap_Break`
- `1400187c FUN_1400187c`

## Referenced strings

```
140040a4 "fs:LDR"
```

## Referenced data

- `14000530 undefined4`
- `14005298 undefined4`
- `14000534 undefined4`
- `14000538 undefined4`
- `1400053c undefined4`
- `1400529c undefined4`

## Decompiled body

```c
void ref_fs_LDR(void)

{
  undefined4 uVar1;
  int iVar2;
  int *piVar3;
  undefined4 in_r3;
  undefined4 local_10;
  
  if (*DAT_14000530 != 0) {
    return;
  }
  local_10 = in_r3;
  uVar1 = FUN_14001adc(DAT_14000534);
  iVar2 = FUN_1400187c(DAT_14000530,DAT_14000534,uVar1,0);
  if (iVar2 < 0) {
    nn::svc::Break(iVar2,0x140004dc);
  }
  FUN_1400092c(*(undefined4 *)(DAT_14000538 + 4));
  piVar3 = (int *)(DAT_1400053c + 7);
  *piVar3 = DAT_1400053c;
  FUN_140009bc(piVar3);
  local_10 = wrap_Break();
  iVar2 = FUN_14000958(&local_10,0);
  if (-(iVar2 >> 0x1f) != 0) {
    nn::svc::Break(iVar2,0x14000520,-(iVar2 >> 0x1f),local_10);
    return;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
