# `ref_Quota_dat_00106eec`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00106eec` |
| Size | `0xce` bytes |
| Kind | regular |
| Source | [`00106eec_ref_Quota_dat_00106eec.c`](../../../src/fs/c/00106eec_ref_Quota_dat_00106eec.c) |

## Signature

```c
int ref_Quota_dat_00106eec(int param_1,int *param_2);
```

## Callers

- `00117fe4 FUN_00117fe4`

## Callees

- `00108b7c FUN_00108b7c`
- `001082e4 FUN_001082e4`
- `0011b11c FUN_0011b11c`
- `00122950 FUN_00122950`
- `0011b0fc FUN_0011b0fc`
- `0011b124 FUN_0011b124`
- `0011b0e6 FUN_0011b0e6`

## Referenced strings

```
00106fbc "/Quota.dat"
```

## Referenced data

- `00106fc8 undefined4`
- `00106fcc undefined4`

## Decompiled body

```c
int ref_Quota_dat_00106eec(int param_1,int *param_2)

{
  int *piVar1;
  undefined4 uVar2;
  int iVar3;
  int *local_38;
  undefined4 local_34;
  undefined4 local_30;
  char local_2c [12];
  undefined1 auStack_20 [12];
  
  FUN_0011b124(auStack_20,"/Quota.dat");
  iVar3 = (**(code **)(*param_2 + 0x2c))(param_2,local_2c,auStack_20);
  if (iVar3 < 0) {
    return iVar3;
  }
  if (local_2c[0] == '\0') {
    return DAT_00106fc8;
  }
  iVar3 = FUN_0011b11c(0x14);
  local_38 = (int *)0x0;
  if (iVar3 != 0) {
    local_38 = (int *)FUN_0011b0fc();
  }
  if (local_38 == (int *)0x0) {
    local_38 = (int *)0x0;
    iVar3 = DAT_00106fcc;
  }
  else {
    local_38[1] = (int)param_2;
    iVar3 = (**(code **)(*local_38 + 0xc))(local_38,&local_30,0,auStack_20,3,0);
    if (iVar3 < 0) {
      local_38[1] = 0;
      FUN_0011b0e6(&local_38);
      return iVar3;
    }
    iVar3 = FUN_0011b11c(0x30);
    local_34 = 0;
    if (iVar3 != 0) {
      local_34 = FUN_00108b7c();
    }
    iVar3 = FUN_001082e4(local_34,local_30,0,0,param_2);
    uVar2 = local_34;
    piVar1 = local_38;
    if (iVar3 < 0) {
      (**(code **)(*local_38 + 0x10))(local_38,local_30);
      local_38[1] = 0;
      FUN_00122950(&local_34);
      FUN_0011b0e6(&local_38);
      return iVar3;
    }
    local_34 = 0;
    *(undefined4 *)(param_1 + 0x14) = uVar2;
    local_38 = (int *)0x0;
    *(int **)(param_1 + 0xc) = piVar1;
    *(undefined4 *)(param_1 + 8) = local_30;
    *(undefined4 *)(param_1 + 4) = uVar2;
    FUN_00122950(&local_34);
    iVar3 = 0;
  }
  FUN_0011b0e6(&local_38);
  return iVar3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
