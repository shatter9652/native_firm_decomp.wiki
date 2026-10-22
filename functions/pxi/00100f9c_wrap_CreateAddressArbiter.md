# `wrap_CreateAddressArbiter`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00100f9c` |
| Size | `0x38` bytes |
| Kind | wrapper (single call) |
| Source | [`00100f9c_wrap_CreateAddressArbiter.c`](../../../src/pxi/c/00100f9c_wrap_CreateAddressArbiter.c) |

## Signature

```c
void wrap_CreateAddressArbiter(void);
```

## Callers

- `00100fd8 FUN_00100fd8`

## Callees

- `001027c4 CreateAddressArbiter`

## Referenced data

- `00100fd4 undefined4`
- `00105038 undefined4`

## Decompiled body

```c
void wrap_CreateAddressArbiter(void)

{
  int *piVar1;
  uint uVar2;
  int local_10;
  
  piVar1 = DAT_00100fd4;
  if (*DAT_00100fd4 == 0) {
    local_10 = 0;
    uVar2 = nn::svc::CreateAddressArbiter(&local_10);
    if ((uVar2 & 0x80000000) == 0) {
      *piVar1 = local_10;
    }
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
