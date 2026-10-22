# `ExitThread`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00124d48` |
| Size | `0x4c` bytes |
| Kind | regular |
| Source | [`00124d48_ExitThread.c`](../../../src/fs/c/00124d48_ExitThread.c) |

## Signature

```c
undefined4 nn::svc::ExitThread(undefined4 *param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `00124d3c FUN_00124d3c`
- `00124a74 FUN_00124a74`
- `001242f8 FUN_001242f8`
- `001249d4 FUN_001249d4`

## Supervisor calls

- `svc 0x9`

## Decompiled body

```c
undefined4 nn::svc::ExitThread(undefined4 *param_1)

{
  undefined4 uVar1;
  
  uVar1 = FUN_001249d4();
  FUN_00124d3c(uVar1);
  (*(code *)param_1[1])(param_1[2],param_1[3]);
  (*(code *)*param_1)(param_1[3]);
  FUN_00124a74();
  uVar1 = 0;
  if (param_1[4] != 0) {
    uVar1 = FUN_001242f8();
  }
  software_interrupt(ExitThread);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
