# `KernelSetState`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00103e14` |
| Size | `0x4c` bytes |
| Kind | regular |
| Source | [`00103e14_KernelSetState.c`](../../../src/pm/c/00103e14_KernelSetState.c) |

## Signature

```c
undefined8 nn::svc::KernelSetState(undefined4 param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `00102c80 FUN_00102c80`
- `00104148 FUN_00104148`

## Supervisor calls

- `svc 0x7c`

## Referenced data

- `00103e5c undefined4`
- `00103e58 undefined4`
- `00106170 undefined4`
- `00106048 undefined4`
- `00103e60 undefined4`

## Decompiled body

```c
undefined8 nn::svc::KernelSetState(undefined4 param_1)

{
  int *piVar1;
  int iVar2;
  
  piVar1 = DAT_00103e5c;
  iVar2 = FUN_00104148(param_1,DAT_00103e5c[0x4a],DAT_00103e58,0);
  if (iVar2 != *piVar1) {
    FUN_00102c80(iVar2,DAT_00103e60);
  }
  software_interrupt(KernelSetState);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
