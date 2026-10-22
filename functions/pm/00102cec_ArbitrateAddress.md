# `ArbitrateAddress`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00102cec` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00102cec_ArbitrateAddress.c`](../../../src/pm/c/00102cec_ArbitrateAddress.c) |

## Signature

```c
void nn::svc::ArbitrateAddress(void);
```

## Callers

- `0010308c wrap_ArbitrateAddress_0010308c`
- `00103ae8 wrap_ArbitrateAddress_00103ae8`
- `00102d04 wrap_ArbitrateAddress`
- `00103414 FUN_00103414`
- `0010352c FUN_0010352c`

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
