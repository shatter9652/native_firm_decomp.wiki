# `wrap_QueryMemory`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00100ffc` |
| Size | `0x64` bytes |
| Kind | wrapper (single call) |
| Source | [`00100ffc_wrap_QueryMemory.c`](../../../src/pxi/c/00100ffc_wrap_QueryMemory.c) |

## Signature

```c
void wrap_QueryMemory(void);
```

## Callers

- `00100fd8 FUN_00100fd8`

## Callees

- `001027dc QueryMemory`

## Referenced data

- `00101060 undefined4`

## Decompiled body

```c
void wrap_QueryMemory(void)

{
  int *piVar1;
  int iVar2;
  uint uVar3;
  bool bVar4;
  uint local_20 [3];
  int local_14;
  undefined1 auStack_10 [4];
  
  uVar3 = 0x10000000;
  do {
    uVar3 = uVar3 - 0x1000;
    iVar2 = nn::svc::QueryMemory(local_20,auStack_10,uVar3);
    piVar1 = DAT_00101060;
    if ((iVar2 < 0) || (local_14 == 0)) break;
    uVar3 = local_20[0];
  } while (0xe000000 < local_20[0]);
  if (uVar3 < 0xe000000) {
    uVar3 = 0xe000000;
  }
  if (DAT_00101060 != (int *)0x0) {
    DAT_00101060[2] = 0;
    piVar1[3] = 0;
    piVar1[5] = -1;
    piVar1[4] = 0;
    piVar1[1] = 0;
    *piVar1 = 0;
  }
  iVar2 = *piVar1;
  bVar4 = iVar2 == 0;
  if (bVar4) {
    iVar2 = piVar1[1];
  }
  if (bVar4 && iVar2 == 0) {
    FUN_001022dc(piVar1 + 3);
    piVar1[1] = uVar3;
    *piVar1 = 0xe000000;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
