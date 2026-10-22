# `wrap_ArbitrateAddress_0011e2e0_0011aa12`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011aa12` |
| Size | `0x14` bytes |
| Kind | wrapper (single call) |
| Source | [`0011aa12_wrap_ArbitrateAddress_0011e2e0_0011aa12.c`](../../../src/fs/c/0011aa12_wrap_ArbitrateAddress_0011e2e0_0011aa12.c) |

## Signature

```c
int * wrap_ArbitrateAddress_0011e2e0_0011aa12(int *param_1,int param_2);
```

## Callers

- `0010b274 FUN_0010b274`
- `0010b5b8 FUN_0010b5b8`
- `00107c0e FUN_00107c0e`
- `0010a63c FUN_0010a63c`
- `00107c54 FUN_00107c54`
- `00107b3a FUN_00107b3a`

## Callees

- `0011e2e0 wrap_ArbitrateAddress_0011e2e0`

## Decompiled body

```c
int * wrap_ArbitrateAddress_0011e2e0_0011aa12(int *param_1,int param_2)

{
  int iVar1;
  
  iVar1 = *(int *)(param_2 + 8);
  *param_1 = iVar1;
  if (iVar1 != 0) {
    wrap_ArbitrateAddress_0011e2e0();
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
