# `wrap_ArbitrateAddress_001252c4`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `001252c4` |
| Size | `0xb0` bytes |
| Kind | wrapper (single call) |
| Source | [`001252c4_wrap_ArbitrateAddress_001252c4.c`](../../../src/fs/c/001252c4_wrap_ArbitrateAddress_001252c4.c) |

## Signature

```c
void wrap_ArbitrateAddress_001252c4(int *param_1);
```

## Callers

- `001251f0 FUN_001251f0`
- `00131e38 FUN_00131e38`

## Callees

- `0011daa0 ArbitrateAddress`

## Referenced data

- `00125374 undefined4`
- `00136090 undefined4`

## Decompiled body

```c
void wrap_ArbitrateAddress_001252c4(int *param_1)

{
  bool bVar1;
  undefined4 *puVar2;
  int *piVar3;
  
  puVar2 = DAT_00125374;
  do {
    while (*param_1 < 1) {
      ClearExclusiveLocal();
      piVar3 = param_1 + 1;
      do {
        bVar1 = (bool)hasExclusiveAccess(piVar3);
      } while (!bVar1);
      *(short *)piVar3 = (short)*piVar3 + 1;
      nn::svc::ArbitrateAddress(*puVar2,param_1,1,1,0,0);
      piVar3 = param_1 + 1;
      do {
        bVar1 = (bool)hasExclusiveAccess(piVar3);
      } while (!bVar1);
      *(short *)piVar3 = (short)*piVar3 + -1;
    }
    bVar1 = (bool)hasExclusiveAccess(param_1);
  } while (!bVar1);
  *param_1 = *param_1 + -1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
