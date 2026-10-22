# `FUN_0011dbfe`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011dbfe` |
| Size | `0x40` bytes |
| Kind | regular |
| Source | [`0011dbfe_FUN_0011dbfe.c`](../../../src/fs/c/0011dbfe_FUN_0011dbfe.c) |

## Signature

```c
void FUN_0011dbfe(int param_1,int param_2,int param_3);
```

## Callers

- `00100668 FUN_00100668`
- `00119d84 FUN_00119d84`

## Callees

- `001007a0 FUN_001007a0`
- `0011dc3e FUN_0011dc3e`
- `00100668 FUN_00100668`
- `00100784 FUN_00100784`

## Decompiled body

```c
void FUN_0011dbfe(int param_1,int param_2,int param_3)

{
  int iVar1;
  int iVar2;
  
  iVar2 = *(int *)(param_1 + 4) + param_2 * 0x20;
  iVar1 = FUN_001007a0(iVar2);
  if (iVar1 != 0) {
    if (param_3 != 0) {
      FUN_0011dc3e(iVar2 + 0x10);
    }
    FUN_0011dc3e(iVar2 + 0xc);
    iVar1 = FUN_00100784(iVar2 + 8);
    if (iVar1 != 0) {
      FUN_00100668(param_1,param_2);
    }
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
