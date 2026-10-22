# `ControlMemory`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14001960` |
| Size | `0x24` bytes |
| Kind | leaf |
| Source | [`14001960_ControlMemory.c`](../../../src/loader/c/14001960_ControlMemory.c) |

## Signature

```c
undefined4 nn::svc::ControlMemory(undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5);
```

## Callers

- `1400276c wrap_ControlMemory`
- `14002818 FUN_14002818`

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
