# `ArbitrateAddress`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085d5c` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`08085d5c_ArbitrateAddress.c`](../../../src/Process9/c/08085d5c_ArbitrateAddress.c) |

## Signature

```c
void nn::svc::ArbitrateAddress(void);
```

## Callers

- `08059dbc wrap_ArbitrateAddress`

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
