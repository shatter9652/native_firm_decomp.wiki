# `UnbindInterrupt`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00102c4c` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`00102c4c_UnbindInterrupt.c`](../../../src/pxi/c/00102c4c_UnbindInterrupt.c) |

## Signature

```c
undefined8 nn::svc::UnbindInterrupt(undefined4 param_1,undefined4 *param_2);
```

## Callers

- `001021a8 FUN_001021a8`
- `00101ff8 wrap_UnbindInterrupt`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x51`

## Decompiled body

```c
undefined8 nn::svc::UnbindInterrupt(undefined4 param_1,undefined4 *param_2)

{
  software_interrupt(UnbindInterrupt);
  return CONCAT44(*param_2,param_1);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
