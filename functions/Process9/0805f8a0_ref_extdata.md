# `ref_extdata`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805f8a0` |
| Size | `0xd2` bytes |
| Kind | regular |
| Source | [`0805f8a0_ref_extdata.c`](../../../src/Process9/c/0805f8a0_ref_extdata.c) |

## Signature

```c
int ref_extdata(undefined4 *param_1,undefined *param_2,undefined1 *param_3,undefined4 param_4,int param_5);
```

## Callers

- `08077454 FUN_08077454`
- `08077474 wrap_extdata`
- `0802bba8 FUN_0802bba8`

## Callees

- `0805c458 FUN_0805c458`
- `0805faa4 FUN_0805faa4`
- `08061090 FUN_08061090`
- `08061b1c FUN_08061b1c`
- `08061cc8 FUN_08061cc8`
- `0802f12a FUN_0802f12a`
- `080602ca FUN_080602ca`
- `08060fb4 FUN_08060fb4`
- `08061a30 FUN_08061a30`
- `08061b48 FUN_08061b48`
- `08061c8c FUN_08061c8c`

## Referenced strings

```
0808f0c0 "/extdata"
```

## Referenced data

- `0805f974 undefined4`
- `0805f978 undefined4`

## Decompiled body

```c
int ref_extdata(undefined4 *param_1,undefined *param_2,undefined1 *param_3,undefined4 param_4,
               int param_5)

{
  ushort uVar1;
  int iVar2;
  undefined4 *puVar3;
  uint uVar4;
  uint uVar5;
  int *piVar6;
  undefined4 auStack_68 [3];
  int local_5c;
  int *local_58 [4];
  uint local_48 [3];
  int aiStack_3c [6];
  undefined4 *puStack_24;
  code *local_20;
  undefined1 *puStack_1c;
  undefined4 local_18;
  
  local_48[2] = *param_1;
  aiStack_3c[2] = 0;
  aiStack_3c[1] = 0;
  local_48[0] = 0;
  local_48[1] = 0;
  puStack_24 = param_1;
  local_20 = (code *)param_2;
  puStack_1c = param_3;
  local_18 = param_4;
  uVar1 = FUN_0802f12a(param_3);
  iVar2 = FUN_0805faa4((int)param_1,local_48,(uint)uVar1,param_5,0);
  if (iVar2 < 0) {
    FUN_08060fb4(local_48);
  }
  else {
    piVar6 = (int *)*param_1;
    puVar3 = (undefined4 *)FUN_080602ca(aiStack_3c + 3,local_48);
    FUN_08061c8c(auStack_68,piVar6,*puVar3,puVar3[1],0,0);
    iVar2 = DAT_0805f978;
    if (local_5c != 0) {
      FUN_08061a30(aiStack_3c,DAT_0805f974);
      uVar5 = *(uint *)(param_3 + 8);
      uVar4 = *(uint *)(param_3 + 4);
      FUN_08061b48(local_58,aiStack_3c);
      FUN_08061b1c((int *)(*local_58[0] + 4),(short *)(DAT_0805f974 + -0x14));
      FUN_0805c458((int *)(*local_58[0] + 4),uVar5);
      FUN_08061b1c((int *)(*local_58[0] + 4),(short *)(DAT_0805f974 + -0x14));
      FUN_0805c458((int *)(*local_58[0] + 4),uVar4);
      iVar2 = (*local_20)(auStack_68,aiStack_3c,local_18);
      FUN_08061cc8(aiStack_3c);
    }
    FUN_08061090(auStack_68);
    FUN_08060fb4(local_48);
  }
  return iVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
