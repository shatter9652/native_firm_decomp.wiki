# `wrap_QueryMemory`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14000a2c` |
| Size | `0x64` bytes |
| Kind | wrapper (single call) |
| Source | [`14000a2c_wrap_QueryMemory.c`](../../../src/loader/c/14000a2c_wrap_QueryMemory.c) |

## Signature

```c
void wrap_QueryMemory(void);
```

## Callers

- `14000a08 FUN_14000a08`

## Callees

- `14000b88 QueryMemory`

## Referenced data

- `14000a90 undefined4`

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
    piVar1 = DAT_14000a90;
    if ((iVar2 < 0) || (local_14 == 0)) break;
    uVar3 = local_20[0];
  } while (0xe000000 < local_20[0]);
  if (uVar3 < 0xe000000) {
    uVar3 = 0xe000000;
  }
  if (DAT_14000a90 != (int *)0x0) {
    DAT_14000a90[2] = 0;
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
    FUN_14001d64(piVar1 + 3);
    piVar1[1] = uVar3;
    *piVar1 = 0xe000000;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
