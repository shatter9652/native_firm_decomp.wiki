# `CreateAddressArbiter`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `001027c4` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`001027c4_CreateAddressArbiter.c`](../../../src/pxi/c/001027c4_CreateAddressArbiter.c) |

## Signature

```c
void nn::svc::CreateAddressArbiter(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00100f9c wrap_CreateAddressArbiter`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x21`

## Decompiled body

```c
void nn::svc::CreateAddressArbiter(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(CreateAddressArbiter);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
