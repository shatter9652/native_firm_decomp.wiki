# `CreateEvent`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00102728` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00102728_CreateEvent.c`](../../../src/pxi/c/00102728_CreateEvent.c) |

## Signature

```c
void nn::svc::CreateEvent(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00100a8c FUN_00100a8c`
- `001000ac ref_PxiFS0`
- `00103364 FUN_00103364`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x17`

## Decompiled body

```c
void nn::svc::CreateEvent(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(CreateEvent);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
