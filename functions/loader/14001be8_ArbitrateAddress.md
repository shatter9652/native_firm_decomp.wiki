# `ArbitrateAddress`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14001be8` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`14001be8_ArbitrateAddress.c`](../../../src/loader/c/14001be8_ArbitrateAddress.c) |

## Signature

```c
void nn::svc::ArbitrateAddress(void);
```

## Callers

- `14000d3c wrap_ArbitrateAddress`
- `14001db8 wrap_ArbitrateAddress_14001db8`
- `14002060 FUN_14002060`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x22`

## Decompiled body

```c
void nn::svc::ArbitrateAddress(void)

{
  software_interrupt(ArbitrateAddress);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
