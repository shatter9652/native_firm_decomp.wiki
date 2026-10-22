# `FUN_0804aaac`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804aaac` |
| Size | `0x8c` bytes |
| Kind | regular |
| Source | [`0804aaac_FUN_0804aaac.c`](../../../src/Process9/c/0804aaac_FUN_0804aaac.c) |

## Signature

```c
int FUN_0804aaac(uint param_1,uint *param_2,uint param_3,uint param_4,uint param_5);
```

## Callers

- `0803b874 FUN_0803b874`
- `08061f98 FUN_08061f98`

## Callees

- `08062bc8 FUN_08062bc8`
- `0805a560 FUN_0805a560`
- `0805568c FUN_0805568c`
- `08055028 FUN_08055028`
- `08063064 FUN_08063064`
- `08054d44 FUN_08054d44`
- `080556c8 FUN_080556c8`

## Referenced data

- `0804ab38 undefined4`
- `0804ab3c undefined4`

## Decompiled body

```c
int FUN_0804aaac(uint param_1,uint *param_2,uint param_3,uint param_4,uint param_5)

{
  int iVar1;
  uint *puVar2;
  uint extraout_r2;
  uint extraout_r3;
  uint extraout_r3_00;
  int iVar3;
  undefined8 uVar4;
  ulonglong uVar5;
  uint local_34 [2];
  byte local_2c [4];
  byte local_28 [4];
  uint uStack_24;
  uint *local_20;
  uint uStack_1c;
  uint local_18;
  
  iVar3 = DAT_0804ab38;
  if ((param_4 & 0xf) == 0) {
    uStack_24 = param_1;
    local_20 = param_2;
    uStack_1c = param_3;
    local_18 = param_4;
    FUN_0805a560(param_1,local_2c,local_28,param_4);
    if (local_2c[0] == 0 && local_28[0] == 0) {
      if ((DAT_0804ab3c & ~param_1) == 0) {
        uVar5 = FUN_08063064(param_1 & 0xff,local_20,uStack_1c,local_18,param_5);
        iVar3 = (int)uVar5;
      }
      else {
        iVar1 = FUN_0805568c(local_34,param_1,extraout_r2,extraout_r3);
        iVar3 = DAT_0804ab38 + 2;
        if ((iVar1 == 0) && (puVar2 = (uint *)FUN_08054d44(local_34[0]), puVar2 != (uint *)0x0)) {
          uVar4 = FUN_080556c8(param_1,(undefined1 *)puVar2,local_34[0],extraout_r3_00);
          if ((int)uVar4 == 0) {
            uVar5 = FUN_08062bc8(puVar2,local_20,uStack_1c,local_18,param_5);
            iVar3 = (int)uVar5;
          }
          FUN_08055028((undefined *)puVar2);
        }
      }
    }
    else {
      iVar3 = DAT_0804ab38 + 9;
    }
  }
  return iVar3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
