# `ref_title`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `080423c0` |
| Size | `0x150` bytes |
| Kind | regular |
| Source | [`080423c0_ref_title.c`](../../../src/Process9/c/080423c0_ref_title.c) |

## Signature

```c
uint ref_title(int *param_1,int *param_2);
```

## Callers

- `080427b4 wrap_title`

## Callees

- `0805b2e4 FUN_0805b2e4`
- `08061090 FUN_08061090`
- `08059a10 FUN_08059a10`
- `08060fb4 FUN_08060fb4`
- `08061b96 FUN_08061b96`
- `08081e5c FUN_08081e5c`
- `0802b0cc thunk_FUN_0802b0cc`
- `08061c8c FUN_08061c8c`
- `0805ad1c FUN_0805ad1c`
- `08076400 FUN_08076400`
- `08061cc8 FUN_08061cc8`
- `0803d4cc FUN_0803d4cc`
- `08055f74 FUN_08055f74`

## Referenced strings

```
0804251c "/title"
```

## Referenced data

- `08042510 undefined4`
- `080d90e8 undefined4`
- `08042514 undefined4`
- `08042518 undefined4`

## Decompiled body

```c
uint ref_title(int *param_1,int *param_2)

{
  uint uVar1;
  int iVar2;
  int *piVar3;
  bool bVar4;
  longlong lVar5;
  uint uStack_a0;
  int local_9c;
  int local_98;
  int local_94;
  uint local_90;
  undefined4 local_8c;
  undefined4 uStack_88;
  int local_84;
  int local_80;
  uint local_7c;
  undefined4 local_78;
  int local_74;
  uint local_70;
  int local_6c;
  int local_64;
  undefined4 **local_60;
  wchar16 *local_5c;
  int local_58 [2];
  undefined4 local_50;
  undefined4 local_4c;
  undefined4 local_48;
  undefined4 *local_44;
  undefined4 local_40;
  undefined4 *local_3c;
  undefined4 local_38;
  undefined4 local_2c;
  int local_28;
  undefined4 auStack_24 [4];
  
  uVar1 = FUN_08076400(*DAT_08042510,&uStack_a0,1);
  if (-1 < (int)uVar1) {
    local_80 = local_9c * local_98;
    local_84 = 0;
    local_6c = 0;
    local_70 = DAT_08042514;
    local_74 = 0;
    uStack_88 = FUN_0805b2e4(*param_1);
    local_78 = 0;
    local_7c = 0;
    local_90 = 0;
    local_8c = 0;
    local_60 = &local_60;
    local_64 = 1;
    local_5c = (wchar16 *)0x1;
    iVar2 = FUN_0805b2e4(*param_1);
    uVar1 = FUN_0805ad1c(iVar2,&local_90,DAT_08042518,&local_64,0,0);
    if (-1 < (int)uVar1) {
      local_7c = local_90;
      local_78 = local_8c;
      piVar3 = (int *)FUN_0805b2e4(*param_1);
      FUN_08061c8c(auStack_24,piVar3,local_7c,local_78,0,0);
      local_3c = (undefined4 *)thunk_FUN_0802b0cc(0x400);
      if (local_3c == (undefined4 *)0x0) {
        local_3c = (undefined4 *)0x0;
      }
      else {
        *local_3c = 1;
        piVar3 = local_3c + 1;
        local_5c = L"/title";
        *piVar3 = (int)(local_3c + 0x42);
        FUN_08061b96(piVar3,0);
        FUN_08059a10(piVar3,local_5c,0);
      }
      uVar1 = FUN_0803d4cc(&local_2c,0);
      if (-1 < (int)uVar1) {
        local_58[0] = 0;
        local_44 = auStack_24;
        local_50 = 0;
        local_4c = 0;
        local_48 = local_2c;
        uVar1 = FUN_08081e5c((int *)&local_3c,(int)auStack_24,local_58);
        if (-1 < (int)uVar1) {
          local_28 = local_58[0];
          uVar1 = 0;
          local_38 = local_4c;
          local_40 = local_50;
        }
      }
      FUN_08061cc8(&local_3c);
      FUN_08061090(auStack_24);
    }
    FUN_08060fb4(&local_90);
    if (-1 < (int)uVar1) {
      lVar5 = FUN_08055f74(local_28,0x14000);
      lVar5 = lVar5 + CONCAT44(local_38,local_40);
      uVar1 = (uint)lVar5;
      bVar4 = DAT_08042514 < uVar1;
      iVar2 = DAT_08042514 - uVar1;
      param_2[2] = local_9c * local_94;
      *param_2 = local_80;
      param_2[3] = local_6c;
      param_2[1] = local_84;
      param_2[4] = local_70;
      param_2[5] = local_74;
      param_2[6] = iVar2;
      param_2[7] = -(uint)bVar4 - (int)((ulonglong)lVar5 >> 0x20);
      uVar1 = 0;
    }
  }
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
