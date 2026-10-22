# `FUN_0806cffc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0806cffc` |
| Size | `0x52` bytes |
| Kind | wrapper (single call) |
| Source | [`0806cffc_FUN_0806cffc.c`](../../../src/Process9/c/0806cffc_FUN_0806cffc.c) |

## Signature

```c
undefined8 FUN_0806cffc(int *param_1,undefined4 *param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `0805faf4 FUN_0805faf4`

## Referenced data

- `0806d050 undefined4`
- `0806d054 undefined4`

## Decompiled body

```c
undefined8
FUN_0806cffc(int *param_1,undefined4 *param_2,undefined4 param_3,undefined4 param_4,
            undefined4 param_5)

{
  int iVar1;
  undefined4 *puVar2;
  int iVar3;
  int iVar4;
  undefined4 local_18;
  
  local_18 = param_4;
  iVar1 = (**(code **)(*param_1 + 0x54))(param_1,&local_18);
  if (-1 < iVar1) {
    puVar2 = (undefined4 *)FUN_0805faf4(0x18);
    if (puVar2 != (undefined4 *)0x0) {
      iVar4 = param_1[2];
      iVar1 = param_1[3];
      iVar3 = param_1[4];
      *puVar2 = DAT_0806d050;
      *(char *)(puVar2 + 1) = (char)iVar4;
      puVar2[2] = local_18;
      puVar2[4] = iVar1;
      puVar2[5] = iVar3;
    }
    *param_2 = puVar2;
    if (puVar2 == (undefined4 *)0x0) {
      return CONCAT44(param_5,DAT_0806d054);
    }
    iVar1 = 0;
  }
  return CONCAT44(param_5,iVar1);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
