# `BindInterrupt`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00102bcc` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`00102bcc_BindInterrupt.c`](../../../src/pxi/c/00102bcc_BindInterrupt.c) |

## Signature

```c
undefined8 nn::svc::BindInterrupt(undefined4 param_1,undefined4 *param_2);
```

## Callers

- `001021a8 FUN_001021a8`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x50`

## Decompiled body

```c
undefined8 nn::svc::BindInterrupt(undefined4 param_1,undefined4 *param_2)

{
  software_interrupt(BindInterrupt);
  return CONCAT44(*param_2,param_1);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
