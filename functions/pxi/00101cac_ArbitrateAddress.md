# `ArbitrateAddress`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00101cac` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00101cac_ArbitrateAddress.c`](../../../src/pxi/c/00101cac_ArbitrateAddress.c) |

## Signature

```c
void nn::svc::ArbitrateAddress(void);
```

## Callers

- `001028a4 wrap_ArbitrateAddress_001028a4`
- `00101ef0 FUN_00101ef0`
- `00101bd0 wrap_ArbitrateAddress`
- `00102d30 wrap_ArbitrateAddress_00102d30`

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
