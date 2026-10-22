# `SetResourceLimitValues`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `001048f0` |
| Size | `0x6c` bytes |
| Kind | wrapper (single call) |
| Source | [`001048f0_SetResourceLimitValues.c`](../../../src/pm/c/001048f0_SetResourceLimitValues.c) |

## Signature

```c
undefined4 nn::svc::SetResourceLimitValues(int *param_1,undefined4 param_2,ushort param_3);
```

## Callers

- `00105494 FUN_00105494`

## Callees

- `00102524 FUN_00102524`

## Supervisor calls

- `svc 0x79`

## Referenced data

- `0010495c undefined4`
- `00104960 undefined4`
- `00106054 undefined4`

## Decompiled body

```c
undefined4 nn::svc::SetResourceLimitValues(int *param_1,undefined4 param_2,ushort param_3)

{
  undefined4 uVar1;
  undefined1 auStack_14 [4];
  
  uVar1 = DAT_0010495c;
  if (*param_1 == 0) {
    software_interrupt(SetResourceLimitValues);
    uVar1 = FUN_00102524(param_1,auStack_14,param_2,param_3 | 3,0,0,
                         *(undefined4 *)(DAT_00104960 + 0xc));
  }
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
