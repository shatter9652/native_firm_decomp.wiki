# `FUN_0805baec`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805baec` |
| Size | `0xae` bytes |
| Kind | regular |
| Source | [`0805baec_FUN_0805baec.c`](../../../src/Process9/c/0805baec_FUN_0805baec.c) |

## Signature

```c
void FUN_0805baec(byte *param_1);
```

## Callers

- `0803c548 FUN_0803c548`
- `0807f6e4 FUN_0807f6e4`

## Callees

- `0806192a FUN_0806192a`
- `0803d1ae FUN_0803d1ae`
- `08059598 FUN_08059598`
- `0803c8d4 FUN_0803c8d4`
- `0803bc9c FUN_0803bc9c`
- `08052eaa FUN_08052eaa`
- `08061918 FUN_08061918`
- `080593ca FUN_080593ca`
- `08052ebc FUN_08052ebc`
- `08051b10 FUN_08051b10`
- `0803cd44 FUN_0803cd44`
- `080595c4 FUN_080595c4`
- `08059a64 FUN_08059a64`

## Referenced data

- `0805bb9c undefined4`
- `0805bba0 undefined4`
- `0805bba4 undefined4`

## Decompiled body

```c
void FUN_0805baec(byte *param_1)

{
  int iVar1;
  uint uVar2;
  int iVar3;
  uint local_28 [5];
  
  iVar3 = 0;
  local_28[0] = 0;
  do {
    FUN_0803c8d4(param_1);
    iVar1 = FUN_08051b10(*(int *)(param_1 + 4));
    if (iVar1 != 0) {
      return;
    }
    iVar1 = *(int *)(param_1 + 4);
    uVar2 = *(uint *)(iVar1 + 0x3c);
    FUN_0806192a();
    *(int *)(iVar1 + 0x54) = *(int *)(iVar1 + 0x54) + 1;
    *(uint *)(iVar1 + 0x58) = *(uint *)(iVar1 + 0x58) | uVar2;
    FUN_08061918();
  } while (((uVar2 & DAT_0805bb9c) == 0) &&
          ((((uVar2 & 0x7ff) >> 9 == 0 || (local_28[0] = local_28[0] + 1, (int)local_28[0] < 2)) &&
           (iVar3 = iVar3 + 1, iVar3 < 10))));
  FUN_0806192a();
  FUN_080593ca((uint)*param_1,(ushort)DAT_0805bba0);
  FUN_0803d1ae(*(int *)(param_1 + 4),local_28);
  FUN_08061918();
  FUN_08059598((int)param_1,500);
  FUN_0803bc9c(param_1);
  FUN_080595c4((int)param_1);
  iVar3 = FUN_08052eaa((uint)*param_1);
  if (iVar3 == 0) {
    FUN_08059a64(DAT_0805bba4,0);
  }
  FUN_08052ebc((uint)*param_1);
  FUN_0803cd44(*(int *)(param_1 + 4),local_28);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
