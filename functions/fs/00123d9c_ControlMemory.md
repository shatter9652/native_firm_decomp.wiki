# `ControlMemory`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00123d9c` |
| Size | `0x24` bytes |
| Kind | leaf |
| Source | [`00123d9c_ControlMemory.c`](../../../src/fs/c/00123d9c_ControlMemory.c) |

## Signature

```c
undefined4 nn::svc::ControlMemory(undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5);
```

## Callers

- `0012342c FUN_0012342c`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x1`

## Decompiled body

```c
undefined4
nn::svc::ControlMemory
          (undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,
          undefined4 param_5)

{
  software_interrupt(ControlMemory);
  *param_1 = param_2;
  return param_5;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
