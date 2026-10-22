# `wrap_ArbitrateAddress_0011e2e0_0011dc80`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011dc80` |
| Size | `0x68` bytes |
| Kind | wrapper (single call) |
| Source | [`0011dc80_wrap_ArbitrateAddress_0011e2e0_0011dc80.c`](../../../src/fs/c/0011dc80_wrap_ArbitrateAddress_0011e2e0_0011dc80.c) |

## Signature

```c
void wrap_ArbitrateAddress_0011e2e0_0011dc80(int param_1,int *param_2);
```

## Callers

- `00123f24 wrap_ArbitrateAddress_0011e2e0_0011dc80_00123f24`

## Callees

- `0011e2e0 wrap_ArbitrateAddress_0011e2e0`

## Decompiled body

```c
void wrap_ArbitrateAddress_0011e2e0_0011dc80(int param_1,int *param_2)

{
  bool bVar1;
  int *piVar2;
  int iVar3;
  int iVar4;
  undefined4 unaff_r4;
  undefined4 unaff_lr;
  
  piVar2 = (int *)(param_1 + 0xc);
  wrap_ArbitrateAddress_0011e2e0();
  if ((int *)*param_2 == param_2) {
    *(undefined4 *)(param_1 + 8) = 0;
  }
  else {
    if (*(int **)(param_1 + 8) == param_2) {
      *(int *)(param_1 + 8) = (*(int **)(param_1 + 8))[1];
    }
    *(int *)param_2[1] = *param_2;
    *(int *)(*param_2 + 4) = param_2[1];
  }
  param_2[1] = 0;
  *param_2 = 0;
  param_2[2] = 0;
  param_2[3] = 0;
  iVar3 = *(int *)(param_1 + 0x14) + -1;
  *(int *)(param_1 + 0x14) = iVar3;
  if (iVar3 != 0) {
    return;
  }
  *(undefined4 *)(param_1 + 0x10) = 0;
  do {
    iVar4 = *piVar2;
    iVar3 = -iVar4;
    bVar1 = (bool)hasExclusiveAccess(piVar2);
  } while (!bVar1);
  *piVar2 = iVar3;
  if (iVar4 != -1 && 0 < iVar3) {
    nn::svc::ArbitrateAddress(*DAT_001249d0,piVar2,0,1,0,0,unaff_r4,unaff_lr);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
