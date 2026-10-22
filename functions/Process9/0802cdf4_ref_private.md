# `ref_private`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802cdf4` |
| Size | `0xce` bytes |
| Kind | regular |
| Source | [`0802cdf4_ref_private.c`](../../../src/Process9/c/0802cdf4_ref_private.c) |

## Signature

```c
uint ref_private(int *param_1,int param_2);
```

## Callers

- `08075994 FUN_08075994`
- `0802b254 FUN_0802b254`

## Callees

- `08061090 FUN_08061090`
- `08061cc8 FUN_08061cc8`
- `0805df8c ref_rw_sys_LocalFriendCodeSeed_A`
- `08061b7c FUN_08061b7c`
- `0805e19a FUN_0805e19a`
- `08061a30 FUN_08061a30`
- `0805df58 FUN_0805df58`
- `0805c568 FUN_0805c568`
- `0805f400 FUN_0805f400`
- `0805e12c FUN_0805e12c`
- `08073e18 FUN_08073e18`

## Referenced strings

```
0802cec8 "/private"
```

## Referenced data

- `0802cec4 undefined4`
- `0808f0a0 undefined4`
- `0808f09c undefined4`
- `0802ced4 undefined4`
- `0802ced8 undefined4`
- `080dd940 undefined4`
- `080dd938 undefined4`
- `080dd93c undefined4`
- `0802cedc undefined4`
- `0802cee0 undefined4`

## Decompiled body

```c
uint ref_private(int *param_1,int param_2)

{
  int *piVar1;
  uint uVar2;
  int iVar3;
  int *piVar4;
  undefined4 local_48;
  int local_44;
  int local_38;
  int local_34;
  int local_30;
  int *local_2c;
  int local_20;
  int *piStack_1c;
  int local_18;
  
  local_38 = *param_1;
  local_30 = param_1[2];
  local_34 = param_1[1];
  piVar4 = (int *)((DAT_0802cec4[1] >> 1) + local_38);
  piVar1 = DAT_0802cec4;
  if ((DAT_0802cec4[1] & 1U) != 0) {
    piVar1 = (int *)(*piVar4 + *DAT_0802cec4);
  }
  local_48 = 0;
  piStack_1c = param_1;
  local_18 = param_2;
  local_2c = (int *)(*(code *)*piVar1)(piVar4,local_34,local_30,0);
  uVar2 = DAT_0802cedc;
  if (local_2c != (int *)0x0) {
    FUN_08061a30(&local_20,"/private");
    FUN_08061b7c(&local_48,*(short **)(local_20 + 4));
    uVar2 = FUN_0805c568(local_2c);
    if (-1 < (int)uVar2) {
      uVar2 = 0;
    }
    FUN_08061cc8(&local_20);
  }
  FUN_08061090(&local_38);
  if ((-1 < (int)uVar2) &&
     (uVar2 = ref_rw_sys_LocalFriendCodeSeed_A(param_1,DAT_0802ced4), -1 < (int)uVar2)) {
    if (local_18 != 0) {
      uVar2 = FUN_0805df58();
      iVar3 = DAT_0802ced8;
      if ((int)uVar2 < 0) {
        return uVar2;
      }
      uVar2 = local_44 + 1;
      *(uint *)(DAT_0802ced8 + 0x20) = uVar2;
      *(uint *)(iVar3 + 0x1c) = *(int *)(iVar3 + 0x1c) + (uint)CARRY4(*(uint *)(iVar3 + 0x18),uVar2)
      ;
      *(uint *)(iVar3 + 0x18) = *(uint *)(iVar3 + 0x18) + uVar2;
    }
    FUN_0805e19a((int)DAT_0802ced4);
    iVar3 = FUN_0805f400((byte *)DAT_0802ced4);
    uVar2 = DAT_0802cee0;
    if ((iVar3 != 0) && (uVar2 = FUN_0805e12c(param_1,DAT_0802ced4,1), -1 < (int)uVar2)) {
      uVar2 = 0;
    }
  }
  return uVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
