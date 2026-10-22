# `ref_Nintendo`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804b524` |
| Size | `0x144` bytes |
| Kind | regular |
| Source | [`0804b524_ref_Nintendo.c`](../../../src/Process9/c/0804b524_ref_Nintendo.c) |

## Signature

```c
int ref_Nintendo(int param_1,uint param_2,int param_3,uint param_4);
```

## Callers

- `0804b6ae wrap_Nintendo`

## Callees

- `0805a5a4 FUN_0805a5a4`
- `0805a7e0 FUN_0805a7e0`
- `0803b51c ref_Nintendo_CA_G3`
- `08059234 FUN_08059234`

## Referenced strings

```
0804b66c "Nintendo"
0804b67c "%s%s%s"
```

## Decompiled body

```c
int ref_Nintendo(int param_1,uint param_2,int param_3,uint param_4)

{
  uint uVar1;
  int iVar2;
  uint uVar3;
  uint local_1a0;
  uint *local_194;
  uint *local_190 [2];
  undefined4 local_188 [32];
  undefined4 auStack_108 [32];
  char local_88 [32];
  uint auStack_68 [17];
  int local_24;
  uint uStack_20;
  int local_1c;
  uint uStack_18;
  
  uStack_18 = param_4;
  local_1c = param_3;
  uStack_20 = param_2;
  local_24 = param_1;
  iVar2 = 0;
  if (((param_2 + param_4 < 0x21) && (param_2 != 0)) && (param_2 + param_4 != 0)) {
    if ((param_3 == 0) || (param_4 == 0)) {
      for (uVar3 = 0; iVar2 = 0, uVar3 < param_2; uVar3 = uVar3 + 1) {
        iVar2 = FUN_08059234(*(uint **)(local_24 + uVar3 * 4),local_190,&local_194);
        if (iVar2 != 0) {
          return iVar2;
        }
        iVar2 = FUN_0805a7e0(local_190[0],local_194,0x40);
        if (iVar2 == 0) {
          return -6;
        }
        iVar2 = FUN_0805a7e0(local_190[0],(uint *)"Nintendo",8);
        if (iVar2 == 0) {
          FUN_0805a7e0(local_194,(uint *)"Nintendo",8);
        }
        FUN_0805a5a4((undefined1 *)auStack_68,0x40,"%s%s%s",(uint)local_190[0]);
        for (uVar1 = 0; uVar1 < param_2; uVar1 = uVar1 + 1) {
          if (uVar1 != uVar3) {
            iVar2 = FUN_08059234(*(uint **)(local_24 + uVar1 * 4),local_190,&local_194);
            if (iVar2 != 0) {
              return iVar2;
            }
            iVar2 = FUN_0805a7e0(auStack_68,local_190[0],0x40);
            if (iVar2 == 0) {
              local_88[uVar3] = '\0';
              break;
            }
          }
        }
        if (uVar1 == param_2) {
          local_88[uVar3] = '\x01';
        }
      }
      uVar3 = 0;
      local_1a0 = 0;
      for (uVar1 = 0; uVar1 < param_2; uVar1 = uVar1 + 1) {
        if (local_88[uVar1] == '\0') {
          auStack_108[local_1a0] = *(undefined4 *)(local_24 + uVar1 * 4);
          local_1a0 = local_1a0 + 1;
        }
        else {
          local_188[uVar3] = *(undefined4 *)(local_24 + uVar1 * 4);
          uVar3 = uVar3 + 1;
        }
      }
      uVar1 = 0;
      while ((uVar1 < uVar3 &&
             (iVar2 = ref_Nintendo_CA_G3((uint *)local_188[uVar1],(int)auStack_108,local_1a0),
             iVar2 == 0))) {
        uVar1 = uVar1 + 1;
      }
    }
    else {
      uVar3 = 0;
      while ((uVar3 < param_2 &&
             (iVar2 = ref_Nintendo_CA_G3(*(uint **)(local_24 + uVar3 * 4),local_1c,param_4),
             iVar2 == 0))) {
        uVar3 = uVar3 + 1;
      }
    }
  }
  else {
    iVar2 = -2;
  }
  return iVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
