# `wrap_ArbitrateAddress_0011b0a0`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011b0a0` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`0011b0a0_wrap_ArbitrateAddress_0011b0a0.c`](../../../src/fs/c/0011b0a0_wrap_ArbitrateAddress_0011b0a0.c) |

## Signature

```c
int * wrap_ArbitrateAddress_0011b0a0(int *param_1);
```

## Callers

- `0010751c FUN_0010751c`
- `00107240 FUN_00107240`

## Callees

- `0011dce8 wrap_ArbitrateAddress_0011dce8`

## Decompiled body

```c
int * wrap_ArbitrateAddress_0011b0a0(int *param_1)

{
  if (*param_1 != 0) {
    wrap_ArbitrateAddress_0011dce8();
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
