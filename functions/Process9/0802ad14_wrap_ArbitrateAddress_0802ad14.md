# `wrap_ArbitrateAddress_0802ad14`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802ad14` |
| Size | `0xc` bytes |
| Kind | wrapper (single call) |
| Source | [`0802ad14_wrap_ArbitrateAddress_0802ad14.c`](../../../src/Process9/c/0802ad14_wrap_ArbitrateAddress_0802ad14.c) |

## Signature

```c
void wrap_ArbitrateAddress_0802ad14(void);
```

## Callers

- `0806060c FUN_0806060c`

## Callees

- `08059dbc wrap_ArbitrateAddress`

## Decompiled body

```c
void wrap_ArbitrateAddress_0802ad14(void)

{
  wrap_ArbitrateAddress();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
