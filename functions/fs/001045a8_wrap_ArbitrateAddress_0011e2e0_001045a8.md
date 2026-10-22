# `wrap_ArbitrateAddress_0011e2e0_001045a8`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `001045a8` |
| Size | `0x14` bytes |
| Kind | wrapper (single call) |
| Source | [`001045a8_wrap_ArbitrateAddress_0011e2e0_001045a8.c`](../../../src/fs/c/001045a8_wrap_ArbitrateAddress_0011e2e0_001045a8.c) |

## Signature

```c
int * wrap_ArbitrateAddress_0011e2e0_001045a8(int *param_1,int param_2);
```

## Callers

- `00104810 FUN_00104810`
- `00104274 FUN_00104274`

## Callees

- `0011e2e0 wrap_ArbitrateAddress_0011e2e0`

## Decompiled body

```c
int * wrap_ArbitrateAddress_0011e2e0_001045a8(int *param_1,int param_2)

{
  *param_1 = param_2;
  if (param_2 != 0) {
    wrap_ArbitrateAddress_0011e2e0(param_2);
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
