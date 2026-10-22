# `wrap_ArbitrateAddress_0011bae4`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011bae4` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`0011bae4_wrap_ArbitrateAddress_0011bae4.c`](../../../src/fs/c/0011bae4_wrap_ArbitrateAddress_0011bae4.c) |

## Signature

```c
int * wrap_ArbitrateAddress_0011bae4(int *param_1);
```

## Callers

- `00104a3a FUN_00104a3a`
- `00104810 FUN_00104810`
- `001045bc FUN_001045bc`
- `00104ba0 FUN_00104ba0`
- `00104274 FUN_00104274`
- `00104a5c FUN_00104a5c`
- `00104618 FUN_00104618`

## Callees

- `0011dce8 wrap_ArbitrateAddress_0011dce8`

## Decompiled body

```c
int * wrap_ArbitrateAddress_0011bae4(int *param_1)

{
  if (*param_1 != 0) {
    wrap_ArbitrateAddress_0011dce8();
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
