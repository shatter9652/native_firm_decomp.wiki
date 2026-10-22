# `wrap_ArbitrateAddress_0011e2e0_0011b7f2`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011b7f2` |
| Size | `0x1a` bytes |
| Kind | wrapper (single call) |
| Source | [`0011b7f2_wrap_ArbitrateAddress_0011e2e0_0011b7f2.c`](../../../src/fs/c/0011b7f2_wrap_ArbitrateAddress_0011e2e0_0011b7f2.c) |

## Signature

```c
int * wrap_ArbitrateAddress_0011e2e0_0011b7f2(int *param_1,int param_2);
```

## Callers

- `00104a3a FUN_00104a3a`
- `001045bc FUN_001045bc`
- `00104ba0 FUN_00104ba0`
- `00104a5c FUN_00104a5c`
- `00104618 FUN_00104618`

## Callees

- `0011e2e0 wrap_ArbitrateAddress_0011e2e0`

## Decompiled body

```c
int * wrap_ArbitrateAddress_0011e2e0_0011b7f2(int *param_1,int param_2)

{
  int iVar1;
  
  iVar1 = *(int *)(param_2 + 0x5a8);
  *param_1 = iVar1;
  if (iVar1 != 0) {
    wrap_ArbitrateAddress_0011e2e0();
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
