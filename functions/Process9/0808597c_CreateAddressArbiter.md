# `CreateAddressArbiter`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0808597c` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`0808597c_CreateAddressArbiter.c`](../../../src/Process9/c/0808597c_CreateAddressArbiter.c) |

## Signature

```c
void nn::svc::CreateAddressArbiter(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `080280a0 wrap_CreateAddressArbiter`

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
