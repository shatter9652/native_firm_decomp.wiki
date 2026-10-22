# `wrap_ArbitrateAddress_0011e2e0_001074f8`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `001074f8` |
| Size | `0x18` bytes |
| Kind | wrapper (single call) |
| Source | [`001074f8_wrap_ArbitrateAddress_0011e2e0_001074f8.c`](../../../src/fs/c/001074f8_wrap_ArbitrateAddress_0011e2e0_001074f8.c) |

## Signature

```c
int * wrap_ArbitrateAddress_0011e2e0_001074f8(int *param_1,int param_2);
```

## Callers

- `0010751c FUN_0010751c`
- `00107240 FUN_00107240`

## Callees

- `0011e2e0 wrap_ArbitrateAddress_0011e2e0`

## Decompiled body

```c
int * wrap_ArbitrateAddress_0011e2e0_001074f8(int *param_1,int param_2)

{
  int iVar1;
  
  iVar1 = *(int *)(param_2 + 0x1a8);
  *param_1 = iVar1;
  if (iVar1 != 0) {
    wrap_ArbitrateAddress_0011e2e0();
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
