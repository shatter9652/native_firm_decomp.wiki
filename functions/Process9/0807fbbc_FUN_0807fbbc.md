# `FUN_0807fbbc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0807fbbc` |
| Size | `0x5a` bytes |
| Kind | regular |
| Source | [`0807fbbc_FUN_0807fbbc.c`](../../../src/Process9/c/0807fbbc_FUN_0807fbbc.c) |

## Signature

```c
bool FUN_0807fbbc(byte *param_1,int *param_2,int *param_3);
```

## Callers

- `0804ed24 FUN_0804ed24`

## Callees

- `08060948 FUN_08060948`
- `0806190c FUN_0806190c`
- `08061940 FUN_08061940`
- `080618b0 FUN_080618b0`
- `0806187c FUN_0806187c`

## Referenced data

- `0807fc18 undefined4`
- `08095278 undefined4`

## Decompiled body

```c
bool FUN_0807fbbc(byte *param_1,int *param_2,int *param_3)

{
  bool bVar1;
  uint uVar2;
  int iVar3;
  undefined4 extraout_r2;
  int iVar4;
  uint extraout_r3;
  
  bVar1 = false;
  if (*DAT_0807fc18 != 0) {
    FUN_08061940();
    bVar1 = false;
    uVar2 = FUN_080618b0(param_1,0,extraout_r2,extraout_r3);
    if (-1 < (int)uVar2) {
      iVar3 = FUN_08060948(uVar2);
      if (iVar3 == 0) {
        FUN_0806190c(10);
      }
      else {
        iVar4 = *(int *)(iVar3 + 0xa8);
        *param_3 = iVar4;
        *param_3 = (uint)*(byte *)(iVar3 + 0x68) * iVar4;
        iVar4 = *(int *)(iVar3 + 0x38) + -1;
        *param_2 = iVar4;
        *param_2 = (uint)*(byte *)(iVar3 + 0x68) * iVar4;
      }
      bVar1 = iVar3 != 0;
      FUN_0806187c(uVar2);
    }
  }
  return bVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
