# `wrap_ArbitrateAddress`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08059dbc` |
| Size | `0x1c` bytes |
| Kind | wrapper (single call) |
| Source | [`08059dbc_wrap_ArbitrateAddress.c`](../../../src/Process9/c/08059dbc_wrap_ArbitrateAddress.c) |

## Signature

```c
void wrap_ArbitrateAddress(void);
```

## Callers

- `0803acf8 FUN_0803acf8`
- `08059dec FUN_08059dec`
- `0805f04c FUN_0805f04c`
- `0802ad14 wrap_ArbitrateAddress_0802ad14`
- `0802e4bc FUN_0802e4bc`
- `0805ab68 wrap_ArbitrateAddress_0805ab68`
- `08034130 FUN_08034130`
- `0804e564 FUN_0804e564`
- `0802e55e FUN_0802e55e`

## Callees

- `08085d5c ArbitrateAddress`

## Referenced data

- `08059dd8 undefined4`
- `08094f54 undefined4`

## Decompiled body

```c
void wrap_ArbitrateAddress(void)

{
  nn::svc::ArbitrateAddress();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
