# `wrap_ArbitrateAddress_0011dc50`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `0011dc50` |
| Size | `0x1c` bytes |
| Kind | wrapper (single call) |
| Source | [`0011dc50_wrap_ArbitrateAddress_0011dc50.c`](../../../src/fs/c/0011dc50_wrap_ArbitrateAddress_0011dc50.c) |

## Signature

```c
void wrap_ArbitrateAddress_0011dc50(undefined4 param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

- `00106966 FUN_00106966`
- `0011dd1a FUN_0011dd1a`
- `001108fc FUN_001108fc`
- `00100758 FUN_00100758`

## Callees

- `0011daa0 ArbitrateAddress`

## Referenced data

- `0011dc6c undefined4`
- `00136090 undefined4`

## Decompiled body

```c
void wrap_ArbitrateAddress_0011dc50(undefined4 param_1,undefined4 param_2,undefined4 param_3)

{
  nn::svc::ArbitrateAddress(*DAT_0011dc6c,param_1,param_2,param_3,0,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
