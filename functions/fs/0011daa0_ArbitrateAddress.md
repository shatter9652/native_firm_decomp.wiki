# `ArbitrateAddress`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011daa0` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`0011daa0_ArbitrateAddress.c`](../../../src/fs/c/0011daa0_ArbitrateAddress.c) |

## Signature

```c
void nn::svc::ArbitrateAddress(void);
```

## Callers

- `001252c4 wrap_ArbitrateAddress_001252c4`
- `0011588c wrap_ArbitrateAddress`
- `001238b0 FUN_001238b0`
- `0011dce8 wrap_ArbitrateAddress_0011dce8`
- `00124dc8 wrap_ArbitrateAddress_00124dc8`
- `0011dc50 wrap_ArbitrateAddress_0011dc50`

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
