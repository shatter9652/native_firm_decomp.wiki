# `ref_fixdata`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08029efc` |
| Size | `0xda` bytes |
| Kind | regular |
| Source | [`08029efc_ref_fixdata.c`](../../../src/Process9/c/08029efc_ref_fixdata.c) |

## Signature

```c
int ref_fixdata(int *param_1);
```

## Callers

- `08029104 FUN_08029104`

## Callees

- `0805fa94 FUN_0805fa94`
- `08061090 FUN_08061090`
- `08061bd0 FUN_08061bd0`
- `0805fb30 FUN_0805fb30`
- `08061cc8 FUN_08061cc8`
- `08061238 FUN_08061238`
- `080602ca FUN_080602ca`
- `08060fb4 FUN_08060fb4`
- `0805fafc FUN_0805fafc`
- `08061cec FUN_08061cec`

## Referenced strings

```
08093614 "/data"
08093620 "/fixdata"
```

## Referenced data

- `08029fd8 undefined4`
- `0808f038 undefined4`
- `0808f03c undefined4`
- `08029fdc undefined4`

## Decompiled body

```c
int ref_fixdata(int *param_1)

{
  int iVar1;
  undefined4 *puVar2;
  undefined *puVar3;
  undefined4 uVar4;
  int *piVar5;
  undefined4 extraout_r2;
  undefined4 extraout_r3;
  undefined4 auStack_58 [3];
  int *local_4c;
  int aiStack_44 [4];
  undefined4 local_34;
  undefined4 local_30;
  undefined4 auStack_2c [2];
  int iStack_24;
  int aiStack_20 [3];
  
  aiStack_44[3] = *param_1;
  local_30 = 0;
  local_34 = 0;
  aiStack_44[1] = 0;
  aiStack_44[2] = 0;
  iVar1 = FUN_0805fafc(param_1,(uint *)(aiStack_44 + 1));
  if (iVar1 < 0) {
    FUN_08060fb4((uint *)(aiStack_44 + 1));
    return iVar1;
  }
  puVar2 = (undefined4 *)FUN_080602ca(auStack_2c,aiStack_44 + 1);
  FUN_0805fb30(auStack_58,(int *)*param_1,*puVar2,puVar2[1]);
  puVar2 = DAT_08029fd8;
  iVar1 = DAT_08029fdc;
  if (local_4c != (int *)0x0) {
    FUN_08061cec(&iStack_24,(short *)*DAT_08029fd8);
    puVar3 = FUN_08061238();
    FUN_0805fa94((int)puVar3,&iStack_24,extraout_r2,extraout_r3);
    piVar5 = local_4c;
    uVar4 = FUN_08061bd0(aiStack_20,&iStack_24);
    iVar1 = (**(code **)(*piVar5 + 0x84))(piVar5,0,uVar4);
    FUN_08061cc8(aiStack_20);
    piVar5 = &iStack_24;
    if (-1 < iVar1) {
      FUN_08061cc8(piVar5);
      FUN_08061cec(aiStack_44,(short *)puVar2[1]);
      uVar4 = FUN_08061bd0(&iStack_24,aiStack_44);
      iVar1 = (**(code **)(*local_4c + 0x84))(local_4c,0,uVar4);
      FUN_08061cc8(&iStack_24);
      piVar5 = aiStack_44;
      if (-1 < iVar1) {
        FUN_08061cc8(piVar5);
        iVar1 = 0;
        goto LAB_08029fc6;
      }
    }
    FUN_08061cc8(piVar5);
  }
LAB_08029fc6:
  FUN_08061090(auStack_58);
  FUN_08060fb4((uint *)(aiStack_44 + 1));
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
