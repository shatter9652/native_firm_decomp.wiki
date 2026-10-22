# `ref_Quota_dat`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00106da4` |
| Size | `0x134` bytes |
| Kind | regular |
| Source | [`00106da4_ref_Quota_dat.c`](../../../src/fs/c/00106da4_ref_Quota_dat.c) |

## Signature

```c
int ref_Quota_dat(int param_1,int *param_2,undefined4 param_3,uint param_4);
```

## Callers

- `00107020 wrap_Quota_dat`

## Callees

- `0011b0cc FUN_0011b0cc`
- `0011b11c FUN_0011b11c`
- `00108a1c FUN_00108a1c`
- `0011b16a FUN_0011b16a`
- `0011b0fc FUN_0011b0fc`
- `0011b14c FUN_0011b14c`
- `0011b13c FUN_0011b13c`
- `0011b124 FUN_0011b124`
- `0011b0e6 FUN_0011b0e6`

## Referenced strings

```
00106ed8 "/Quota.dat"
```

## Referenced data

- `00106ee4 undefined4`
- `001360a8 undefined4`
- `001360ac undefined4`
- `00106ee8 undefined4`

## Decompiled body

```c
int ref_Quota_dat(int param_1,int *param_2,undefined4 param_3,uint param_4)

{
  char cVar1;
  uint uVar2;
  int iVar3;
  int *piVar4;
  char *pcVar5;
  int *local_40;
  int *local_3c;
  int *local_38;
  undefined1 auStack_34 [16];
  int iStack_24;
  int *local_20;
  undefined4 local_1c;
  uint uStack_18;
  
  iStack_24 = param_1;
  local_20 = param_2;
  local_1c = param_3;
  uStack_18 = param_4;
  FUN_0011b16a(&local_38,param_2);
  pcVar5 = "/Quota.dat";
  iVar3 = *local_38;
  piVar4 = (int *)(iVar3 + 4);
  if (*piVar4 != 0) {
    if (0xf6 < (*piVar4 - (int)piVar4) - 8U) {
      FUN_0011b14c(piVar4,0x7b);
    }
    for (uVar2 = *(uint *)(iVar3 + 8); uVar2 < 0xfe; uVar2 = uVar2 + 1) {
      cVar1 = *pcVar5;
      if (cVar1 == '\0') {
        FUN_0011b0cc();
        goto LAB_00106df0;
      }
      pcVar5 = pcVar5 + 1;
      *(char *)(*piVar4 + uVar2) = cVar1;
    }
    FUN_0011b13c();
  }
LAB_00106df0:
  FUN_0011b124(auStack_34,*(undefined4 *)(*local_20 + 4));
  iVar3 = FUN_0011b11c(0x14);
  local_3c = (int *)0x0;
  if (iVar3 != 0) {
    local_3c = (int *)FUN_0011b0fc();
  }
  iVar3 = DAT_00106ee8;
  if (local_3c == (int *)0x0) {
LAB_00106ece:
    FUN_0011b0e6(&local_3c);
  }
  else {
    local_3c[1] = param_1;
    iVar3 = (**(code **)(*local_3c + 0x34))
                      (local_3c,DAT_00106ee4[1],auStack_34,*DAT_00106ee4,0x48,0);
    if ((iVar3 < 0) ||
       (iVar3 = (**(code **)(*local_3c + 0xc))
                          (local_3c,&local_40,DAT_00106ee4[1],auStack_34,3,*DAT_00106ee4), iVar3 < 0
       )) {
      local_3c[1] = 0;
      FUN_0011b0e6(&local_3c);
      return iVar3;
    }
    iVar3 = FUN_00108a1c(local_40,local_1c,0,0,0x1000,0x7e,local_1c,param_4 >> 0xc);
    if (iVar3 < 0) {
      (**(code **)(*local_3c + 0x10))(local_3c,local_40);
      (**(code **)(*local_3c + 0x20))(local_3c,DAT_00106ee4[1],auStack_34);
      local_3c[1] = 0;
    }
    else {
      iVar3 = (**(code **)(*local_40 + 0x24))();
      if (-1 < iVar3) {
        (**(code **)(*local_3c + 0x10))(local_3c,local_40);
        local_3c[1] = 0;
        iVar3 = 0;
        goto LAB_00106ece;
      }
      (**(code **)(*local_3c + 0x10))();
      local_3c[1] = 0;
    }
    FUN_0011b0e6(&local_3c);
  }
  return iVar3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
