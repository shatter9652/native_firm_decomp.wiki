# `wrap_ArbitrateAddress_0011e2e0_00119f5c`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00119f5c` |
| Size | `0x14` bytes |
| Kind | wrapper (single call) |
| Source | [`00119f5c_wrap_ArbitrateAddress_0011e2e0_00119f5c.c`](../../../src/fs/c/00119f5c_wrap_ArbitrateAddress_0011e2e0_00119f5c.c) |

## Signature

```c
int * wrap_ArbitrateAddress_0011e2e0_00119f5c(int *param_1,int param_2);
```

## Callers

- `0010aa04 FUN_0010aa04`
- `00109f34 FUN_00109f34`
- `0010a684 FUN_0010a684`

## Callees

- `0011e2e0 wrap_ArbitrateAddress_0011e2e0`

## Decompiled body

```c
int * wrap_ArbitrateAddress_0011e2e0_00119f5c(int *param_1,int param_2)

{
  *param_1 = param_2;
  if (param_2 != 0) {
    wrap_ArbitrateAddress_0011e2e0(param_2);
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
