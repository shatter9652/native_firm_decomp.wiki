# `ref_rw_sys_LocalFriendCodeSeed_A`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805df8c` |
| Size | `0x9e` bytes |
| Kind | regular |
| Source | [`0805df8c_ref_rw_sys_LocalFriendCodeSeed_A.c`](../../../src/Process9/c/0805df8c_ref_rw_sys_LocalFriendCodeSeed_A.c) |

## Signature

```c
int ref_rw_sys_LocalFriendCodeSeed_A(int *param_1,uint *param_2);
```

## Callers

- `080759b4 FUN_080759b4`
- `0802cdf4 ref_private`

## Callees

- `0805b400 FUN_0805b400`
- `08031020 FUN_08031020`
- `08060088 FUN_08060088`
- `08061cc8 FUN_08061cc8`
- `0802f080 FUN_0802f080`
- `08061b7c FUN_08061b7c`
- `08061a30 FUN_08061a30`
- `0805a72c FUN_0805a72c`
- `0802f0b0 FUN_0802f0b0`

## Referenced strings

```
080935bc "/rw/sys/LocalFriendCodeSeed_A"
080935da "/rw/sys/LocalFriendCodeSeed_B"
```

## Referenced data

- `0805e02c undefined4`
- `08093484 undefined4`
- `08093488 undefined4`

## Decompiled body

```c
int ref_rw_sys_LocalFriendCodeSeed_A(int *param_1,uint *param_2)

{
  undefined4 *puVar1;
  int iVar2;
  int iVar3;
  undefined8 uVar4;
  undefined4 auStack_50 [6];
  uint *local_38 [4];
  int local_28;
  undefined4 auStack_24 [4];
  
  FUN_0802f080(param_2);
  local_38[2] = param_2 + 2;
  FUN_0805b400(auStack_50);
  iVar3 = 0;
  local_38[0] = (uint *)*DAT_0805e02c;
  local_38[1] = (uint *)DAT_0805e02c[1];
  do {
    FUN_08061a30(&local_28,(char *)local_38[iVar3]);
    puVar1 = FUN_08061b7c(auStack_24,*(short **)(local_28 + 4));
    iVar2 = FUN_08031020((int)auStack_50,*param_1,param_1[1],param_1[2],puVar1,1);
    if (-1 < iVar2) {
      FUN_08061cc8(&local_28);
      break;
    }
    FUN_08061cc8(&local_28);
    iVar3 = iVar3 + 1;
  } while (iVar3 < 2);
  if (-1 < iVar2) {
    iVar2 = FUN_0805a72c((int)auStack_50,local_38 + 3,0,0,local_38[2],0x110);
    if (-1 < iVar2) {
      iVar2 = 0;
    }
  }
  FUN_08060088(auStack_50);
  if (-1 < iVar2) {
    uVar4 = FUN_0802f0b0();
    *(undefined8 *)(param_2 + 0x46) = uVar4;
    iVar2 = 0;
  }
  return iVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
