# `ExitThread`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00102be4` |
| Size | `0x4c` bytes |
| Kind | regular |
| Source | [`00102be4_ExitThread.c`](../../../src/pxi/c/00102be4_ExitThread.c) |

## Signature

```c
undefined4 nn::svc::ExitThread(undefined4 *param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `00101e50 FUN_00101e50`
- `001029b0 FUN_001029b0`
- `00102bc0 FUN_00102bc0`
- `00102770 FUN_00102770`

## Supervisor calls

- `svc 0x9`

## Decompiled body

```c
undefined4 nn::svc::ExitThread(undefined4 *param_1)

{
  undefined4 uVar1;
  
  uVar1 = FUN_00101e50();
  FUN_00102bc0(uVar1);
  (*(code *)param_1[1])(param_1[2],param_1[3]);
  (*(code *)*param_1)(param_1[3]);
  FUN_001029b0();
  uVar1 = 0;
  if (param_1[4] != 0) {
    uVar1 = FUN_00102770();
  }
  software_interrupt(ExitThread);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
