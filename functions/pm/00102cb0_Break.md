# `Break`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00102cb0` |
| Size | `0x4` bytes |
| Kind | thunk |
| Source | [`00102cb0_Break.c`](../../../src/pm/c/00102cb0_Break.c) |

## Signature

```c
undefined8 nn::svc::Break(undefined4 param_1,undefined4 param_2);
```

## Callers

- `00102c80 FUN_00102c80`
- `00102524 FUN_00102524`
- `00104b90 TerminateProcess`
- `001047b0 FUN_001047b0`
- `001029d4 TerminateProcess`
- `00102054 SetResourceLimitValues`
- `00101ed8 FUN_00101ed8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined8 nn::svc::Break(undefined4 param_1,undefined4 param_2)

{
  code *pcVar1;
  
  pcVar1 = (code *)*DAT_00103834;
  if (pcVar1 != (code *)0x0) {
    *DAT_00103834 = 0;
    (*pcVar1)(0,0,0,0,0,param_2);
  }
  software_interrupt(0x3c);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
