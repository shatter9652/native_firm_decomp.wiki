# `wrap_ArbitrateAddress_0805ab68`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805ab68` |
| Size | `0xc` bytes |
| Kind | wrapper (single call) |
| Source | [`0805ab68_wrap_ArbitrateAddress_0805ab68.c`](../../../src/Process9/c/0805ab68_wrap_ArbitrateAddress_0805ab68.c) |

## Signature

```c
void wrap_ArbitrateAddress_0805ab68(void);
```

## Callers

- `08056734 FUN_08056734`
- `080607e0 FUN_080607e0`

## Callees

- `08059dbc wrap_ArbitrateAddress`

## Decompiled body

```c
void wrap_ArbitrateAddress_0805ab68(void)

{
  wrap_ArbitrateAddress();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
