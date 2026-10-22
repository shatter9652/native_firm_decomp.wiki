# `SetResourceLimitValues`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00103fe0` |
| Size | `0xb4` bytes |
| Kind | regular |
| Source | [`00103fe0_SetResourceLimitValues.c`](../../../src/pm/c/00103fe0_SetResourceLimitValues.c) |

## Signature

```c
undefined4 nn::svc::SetResourceLimitValues(int *param_1,undefined4 param_2,undefined4 param_3,ushort param_4);
```

## Callers

- `00105494 FUN_00105494`

## Callees

- `00104b90 TerminateProcess`
- `001029d4 TerminateProcess`

## Supervisor calls

- `svc 0x79`

## Referenced data

- `00104094 undefined4`
- `00106048 undefined4`
- `00104098 undefined4`
- `00106054 undefined4`

## Decompiled body

```c
undefined4
nn::svc::SetResourceLimitValues(int *param_1,undefined4 param_2,undefined4 param_3,ushort param_4)

{
  undefined4 uVar1;
  undefined4 local_28;
  undefined4 local_24;
  undefined4 local_20;
  undefined4 local_1c;
  
  if (param_1[0xe] == *DAT_00104094) {
    uVar1 = DAT_00104098;
    if (*param_1 == 0) {
      software_interrupt(SetResourceLimitValues);
      local_28 = 0;
      local_24 = 0;
      local_1c = 0;
      local_20 = 2;
      uVar1 = TerminateProcess(param_1,param_2,param_3,&local_28,param_4 | 1,0,DAT_00104094[3]);
    }
    return uVar1;
  }
  uVar1 = TerminateProcess(param_1,param_2);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
