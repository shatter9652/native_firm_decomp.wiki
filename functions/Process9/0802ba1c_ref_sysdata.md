# `ref_sysdata`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802ba1c` |
| Size | `0x174` bytes |
| Kind | regular |
| Source | [`0802ba1c_ref_sysdata.c`](../../../src/Process9/c/0802ba1c_ref_sysdata.c) |

## Signature

```c
uint ref_sysdata(int *param_1,uint *param_2,char *param_3,int param_4);
```

## Callers

- `0805ad1c FUN_0805ad1c`

## Callees

- `08061090 FUN_08061090`
- `0805f97c FUN_0805f97c`
- `0805f9f0 FUN_0805f9f0`
- `08061d68 FUN_08061d68`
- `080602ca FUN_080602ca`
- `0805f748 FUN_0805f748`
- `08060fb4 FUN_08060fb4`
- `0802b0cc thunk_FUN_0802b0cc`
- `08061c8c FUN_08061c8c`
- `0802cc1c FUN_0802cc1c`
- `0802d1dc FUN_0802d1dc`
- `0802dfda FUN_0802dfda`
- `0802c9c4 FUN_0802c9c4`
- `08061a0e FUN_08061a0e`
- `0805f856 FUN_0805f856`

## Referenced strings

```
0808f0dc "/sysdata"
```

## Referenced data

- `0802bb90 undefined4`
- `0802bb94 undefined4`
- `0802bb98 undefined4`
- `0802bb9c undefined4`
- `0809131c undefined *`
- `0802bba0 undefined4`
- `0802bba4 undefined4`

## Decompiled body

```c
uint ref_sysdata(int *param_1,uint *param_2,char *param_3,int param_4)

{
  char cVar1;
  uint uVar2;
  undefined4 *puVar3;
  int iVar4;
  uint *puVar5;
  int *piVar6;
  int iVar7;
  undefined8 uVar8;
  undefined4 auStack_74 [3];
  int *local_68;
  uint local_64 [4];
  int local_54;
  uint local_50;
  uint local_4c;
  undefined4 auStack_48 [3];
  int local_3c [4];
  undefined4 auStack_2c [2];
  int *piStack_24;
  uint *local_20;
  char *pcStack_1c;
  int iStack_18;
  
  uVar2 = DAT_0802bb90;
  if (*param_3 == '\0') {
    local_64[2] = *param_1;
    local_3c[2] = 0;
    local_3c[1] = 0;
    local_64[0] = 0;
    local_64[1] = 0;
    piStack_24 = param_1;
    local_20 = param_2;
    pcStack_1c = param_3;
    iStack_18 = param_4;
    uVar2 = FUN_0802d1dc((int)param_1,local_64,param_3,param_4);
    if (-1 < (int)uVar2) {
      piVar6 = (int *)*param_1;
      puVar3 = (undefined4 *)FUN_080602ca(auStack_2c,local_64);
      FUN_08061c8c(auStack_74,piVar6,*puVar3,puVar3[1],0,0);
      uVar2 = DAT_0802bb98;
      if (local_68 != (int *)0x0) {
        FUN_0805f856(local_3c,DAT_0802bb94);
        piVar6 = local_68;
        puVar3 = FUN_0805f97c(auStack_48,*(uint **)(local_3c[0] + 4));
        uVar2 = (**(code **)(*piVar6 + 0x34))(piVar6,0,puVar3);
        if (((((uVar2 & 0x3ffff) >> 10 != 0x11) || ((uVar2 & 0x3ff) < 0xb4)) ||
            (199 < (uVar2 & 0x3ff))) && ((int)uVar2 < 0)) {
          FUN_0805f9f0(local_3c);
          FUN_08061090(auStack_74);
          FUN_08060fb4(local_64);
          return uVar2;
        }
        puVar3 = (undefined4 *)thunk_FUN_0802b0cc(300);
        if (puVar3 == (undefined4 *)0x0) {
          local_54 = 0;
        }
        else {
          FUN_08061d68(puVar3,300);
          puVar3 = (undefined4 *)FUN_0802cc1c(puVar3);
          *puVar3 = DAT_0802bb9c;
          iVar4 = FUN_08061a0e((int)(puVar3 + 8),DAT_0802bba0,8,0x20);
          local_54 = iVar4 + -0x20;
          *(undefined4 *)(iVar4 + 0x100) = 0;
          *(undefined4 *)(iVar4 + 0x104) = 0xffffffff;
          *(undefined4 *)(iVar4 + 0x108) = 0xffffffff;
        }
        if (local_54 == 0) {
          uVar2 = DAT_0802bba4 - 1;
        }
        else {
          cVar1 = param_3[1];
          uVar8 = FUN_0805f856(local_3c + 3,DAT_0802bb94);
          FUN_0802c9c4(local_54,local_68,(int *)uVar8,cVar1);
          FUN_0805f9f0(local_3c + 3);
          iVar4 = local_54;
          iVar7 = *param_1;
          puVar5 = (uint *)FUN_080602ca(local_3c + 1,local_64);
          FUN_0805f748(&local_50,iVar7,iVar4,*puVar5,puVar5[1],0);
          uVar2 = DAT_0802bba4;
          if (local_50 != 0 || local_4c != 0) {
            local_54 = 0;
            *local_20 = local_50;
            local_20[1] = local_4c;
            uVar2 = 0;
          }
        }
        FUN_0802dfda(&local_54);
        FUN_0805f9f0(local_3c);
      }
      FUN_08061090(auStack_74);
    }
    FUN_08060fb4(local_64);
  }
  return uVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
