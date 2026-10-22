# `wrap_ArbitrateAddress_0011e2e0_00119ecc`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00119ecc` |
| Size | `0x28` bytes |
| Kind | wrapper (single call) |
| Source | [`00119ecc_wrap_ArbitrateAddress_0011e2e0_00119ecc.c`](../../../src/fs/c/00119ecc_wrap_ArbitrateAddress_0011e2e0_00119ecc.c) |

## Signature

```c
int * wrap_ArbitrateAddress_0011e2e0_00119ecc(int *param_1,int param_2);
```

## Callers

- `0010b274 FUN_0010b274`
- `0010aa04 FUN_0010aa04`
- `00110aac FUN_00110aac`
- `0010a684 FUN_0010a684`

## Callees

- `0011e2e0 wrap_ArbitrateAddress_0011e2e0`

## Referenced data

- `00119ef4 undefined4`

## Decompiled body

```c
int * wrap_ArbitrateAddress_0011e2e0_00119ecc(int *param_1,int param_2)

{
  int iVar1;
  
  if (param_2 == 1) {
    iVar1 = DAT_00119ef4 + 0xc;
  }
  else {
    iVar1 = DAT_00119ef4;
    if (param_2 != 2) {
      *param_1 = 0;
      return param_1;
    }
  }
  *param_1 = iVar1;
  if (iVar1 != 0) {
    wrap_ArbitrateAddress_0011e2e0();
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
