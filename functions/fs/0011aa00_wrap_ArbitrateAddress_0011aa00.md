# `wrap_ArbitrateAddress_0011aa00`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011aa00` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`0011aa00_wrap_ArbitrateAddress_0011aa00.c`](../../../src/fs/c/0011aa00_wrap_ArbitrateAddress_0011aa00.c) |

## Signature

```c
int * wrap_ArbitrateAddress_0011aa00(int *param_1);
```

## Callers

- `0010b274 FUN_0010b274`
- `0010aa04 FUN_0010aa04`
- `0010b5b8 FUN_0010b5b8`
- `00107c0e FUN_00107c0e`
- `0010a63c FUN_0010a63c`
- `00109f34 FUN_00109f34`
- `00107c54 FUN_00107c54`
- `0010a684 FUN_0010a684`
- `00107b3a FUN_00107b3a`

## Callees

- `0011dce8 wrap_ArbitrateAddress_0011dce8`

## Decompiled body

```c
int * wrap_ArbitrateAddress_0011aa00(int *param_1)

{
  if (*param_1 != 0) {
    wrap_ArbitrateAddress_0011dce8();
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
