# `CreateAddressArbiter`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14000b70` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`14000b70_CreateAddressArbiter.c`](../../../src/loader/c/14000b70_CreateAddressArbiter.c) |

## Signature

```c
void nn::svc::CreateAddressArbiter(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `140009cc wrap_CreateAddressArbiter`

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
