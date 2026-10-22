# `ControlMemory`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `0010222c` |
| Size | `0x24` bytes |
| Kind | leaf |
| Source | [`0010222c_ControlMemory.c`](../../../src/sm/c/0010222c_ControlMemory.c) |

## Signature

```c
undefined4 nn::svc::ControlMemory(undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5);
```

## Callers

- `00100a64 wrap_ControlMemory`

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
