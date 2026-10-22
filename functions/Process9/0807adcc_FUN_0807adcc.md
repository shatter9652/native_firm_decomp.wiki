# `FUN_0807adcc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0807adcc` |
| Size | `0x78` bytes |
| Kind | regular |
| Source | [`0807adcc_FUN_0807adcc.c`](../../../src/Process9/c/0807adcc_FUN_0807adcc.c) |

## Signature

```c
void FUN_0807adcc(int *param_1,int param_2,int param_3,uint param_4);
```

## Callers

- `0807ad98 FUN_0807ad98`
- `0807b15e FUN_0807b15e`

## Callees

- `08051b20 FUN_08051b20`
- `08061dbc FUN_08061dbc`
- `080529c8 FUN_080529c8`
- `08050d78 FUN_08050d78`
- `08051e5c FUN_08051e5c`
- `0807b050 FUN_0807b050`

## Referenced data

- `0807ae44 undefined4`
- `080e2d68 undefined4`

## Decompiled body

```c
void FUN_0807adcc(int *param_1,int param_2,int param_3,uint param_4)

{
  int iVar1;
  undefined4 extraout_r2;
  uint extraout_r3;
  uint extraout_r3_00;
  uint uVar2;
  uint uVar3;
  undefined8 uVar4;
  longlong lVar5;
  byte local_30 [3];
  uint auStack_2d [3];
  int *local_20;
  int local_1c;
  int local_18;
  
  local_20 = param_1;
  local_1c = param_2;
  local_18 = param_3;
  uVar4 = FUN_08050d78(param_1,param_3,param_3,param_4);
  uVar3 = (uint)*(byte *)uVar4 * 0x1000;
  lVar5 = FUN_08051b20(uVar3,0);
  if (-1 < (int)lVar5) {
    uVar4 = FUN_08050d78(local_20,local_1c,extraout_r2,extraout_r3);
    FUN_08061dbc((uint *)local_30,(uint *)uVar4,0xb,extraout_r3_00);
    uVar2 = 0;
    do {
      uVar4 = FUN_080529c8((int)DAT_0807ae44,(uint)local_30[0] * 0x1000 + uVar2,0x200,1);
      if ((int)uVar4 < 0) {
        return;
      }
      iVar1 = FUN_08051e5c(DAT_0807ae44,uVar3 + uVar2,0x200,0);
      if (iVar1 < 0) {
        return;
      }
      uVar2 = uVar2 + 0x200;
    } while (uVar2 < 0x1000);
    FUN_0807b050(local_20,local_1c,auStack_2d,local_18);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
