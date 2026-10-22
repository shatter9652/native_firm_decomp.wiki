# `ArbitrateAddress`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `00101c34` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00101c34_ArbitrateAddress.c`](../../../src/sm/c/00101c34_ArbitrateAddress.c) |

## Signature

```c
void nn::svc::ArbitrateAddress(void);
```

## Callers

- `00101640 FUN_00101640`
- `00101338 wrap_ArbitrateAddress`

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
