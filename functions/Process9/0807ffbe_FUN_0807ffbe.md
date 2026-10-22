# `FUN_0807ffbe`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0807ffbe` |
| Size | `0x4c` bytes |
| Kind | regular |
| Source | [`0807ffbe_FUN_0807ffbe.c`](../../../src/Process9/c/0807ffbe_FUN_0807ffbe.c) |

## Signature

```c
undefined4 FUN_0807ffbe(byte *param_1,undefined4 param_2,int param_3);
```

## Callers

- `0807e3fc FUN_0807e3fc`

## Callees

- `0807fb92 FUN_0807fb92`
- `0805f4ce FUN_0805f4ce`
- `080602ac FUN_080602ac`

## Decompiled body

```c
undefined4 FUN_0807ffbe(byte *param_1,undefined4 param_2,int param_3)

{
  int iVar1;
  byte *pbVar2;
  
  iVar1 = FUN_0805f4ce(param_1,0x2e,param_3);
  if (iVar1 == 0) {
    return 0;
  }
  pbVar2 = (byte *)FUN_080602ac((int)param_1,param_3);
  iVar1 = FUN_0805f4ce(pbVar2,0,param_3);
  if (iVar1 == 0) {
    pbVar2 = (byte *)FUN_080602ac((int)pbVar2,param_3);
    iVar1 = FUN_0807fb92(pbVar2,10,param_3);
    if (iVar1 == 0) {
      return 0;
    }
  }
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
