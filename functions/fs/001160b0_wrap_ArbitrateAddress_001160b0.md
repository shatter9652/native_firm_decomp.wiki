# `wrap_ArbitrateAddress_001160b0`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `001160b0` |
| Size | `0xe` bytes |
| Kind | wrapper (single call) |
| Source | [`001160b0_wrap_ArbitrateAddress_001160b0.c`](../../../src/fs/c/001160b0_wrap_ArbitrateAddress_001160b0.c) |

## Signature

```c
undefined4 * wrap_ArbitrateAddress_001160b0(undefined4 *param_1);
```

## Callers

- `00121fe0 FUN_00121fe0`
- `00121e02 FUN_00121e02`
- `00121f14 FUN_00121f14`

## Callees

- `0011dce8 wrap_ArbitrateAddress_0011dce8`

## Decompiled body

```c
undefined4 * wrap_ArbitrateAddress_001160b0(undefined4 *param_1)

{
  wrap_ArbitrateAddress_0011dce8(*param_1);
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
