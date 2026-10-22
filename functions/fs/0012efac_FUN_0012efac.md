# `FUN_0012efac`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0012efac` |
| Size | `0xa8` bytes |
| Kind | regular |
| Source | [`0012efac_FUN_0012efac.c`](../../../src/fs/c/0012efac_FUN_0012efac.c) |

## Signature

```c
void FUN_0012efac(undefined4 *param_1);
```

## Callers

- `0012e2f8 FUN_0012e2f8`
- `0012e764 FUN_0012e764`

## Callees

- `001152ac FUN_001152ac`
- `0010047c FUN_0010047c`
- `00131d68 FUN_00131d68`

## Referenced data

- `0012f054 undefined4`

## Decompiled body

```c
void FUN_0012efac(undefined4 *param_1)

{
  bool bVar1;
  int iVar2;
  int *piVar3;
  
  *param_1 = DAT_0012f054;
  FUN_001152ac(param_1);
  iVar2 = param_1[5];
  if (iVar2 != 0) {
    piVar3 = (int *)(iVar2 + 8);
    do {
      iVar2 = *piVar3;
      bVar1 = (bool)hasExclusiveAccess(piVar3);
    } while (!bVar1);
    *piVar3 = iVar2 + -1;
    if ((iVar2 + -1 == 0) && (param_1[5] != 0)) {
      FUN_00131d68();
    }
  }
  iVar2 = param_1[4];
  if (iVar2 != 0) {
    piVar3 = (int *)(iVar2 + 8);
    do {
      iVar2 = *piVar3;
      bVar1 = (bool)hasExclusiveAccess(piVar3);
    } while (!bVar1);
    *piVar3 = iVar2 + -1;
    if ((iVar2 + -1 == 0) && (param_1[4] != 0)) {
      FUN_00131d68();
    }
  }
  FUN_0010047c(param_1,0x28);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
