# `ExitThread`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00103840` |
| Size | `0x4c` bytes |
| Kind | regular |
| Source | [`00103840_ExitThread.c`](../../../src/pm/c/00103840_ExitThread.c) |

## Signature

```c
undefined4 nn::svc::ExitThread(undefined4 *param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `00101e4c FUN_00101e4c`
- `001024c8 FUN_001024c8`
- `00102424 FUN_00102424`
- `001023d8 FUN_001023d8`

## Supervisor calls

- `svc 0x9`

## Decompiled body

```c
undefined4 nn::svc::ExitThread(undefined4 *param_1)

{
  undefined4 uVar1;
  
  uVar1 = FUN_001023d8();
  FUN_001024c8(uVar1);
  (*(code *)param_1[1])(param_1[2],param_1[3]);
  (*(code *)*param_1)(param_1[3]);
  FUN_00102424();
  uVar1 = 0;
  if (param_1[4] != 0) {
    uVar1 = FUN_00101e4c();
  }
  software_interrupt(ExitThread);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
