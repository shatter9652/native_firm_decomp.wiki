# `wrap_ArbitrateAddress_00119eba`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00119eba` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`00119eba_wrap_ArbitrateAddress_00119eba.c`](../../../src/fs/c/00119eba_wrap_ArbitrateAddress_00119eba.c) |

## Signature

```c
int * wrap_ArbitrateAddress_00119eba(int *param_1);
```

## Callers

- `0010b274 FUN_0010b274`
- `0010aa04 FUN_0010aa04`
- `00110aac FUN_00110aac`
- `0010a684 FUN_0010a684`

## Callees

- `0011dce8 wrap_ArbitrateAddress_0011dce8`

## Decompiled body

```c
int * wrap_ArbitrateAddress_00119eba(int *param_1)

{
  if (*param_1 != 0) {
    wrap_ArbitrateAddress_0011dce8();
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
