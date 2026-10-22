# `wrap_CreateAddressArbiter`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `140009cc` |
| Size | `0x38` bytes |
| Kind | wrapper (single call) |
| Source | [`140009cc_wrap_CreateAddressArbiter.c`](../../../src/loader/c/140009cc_wrap_CreateAddressArbiter.c) |

## Signature

```c
void wrap_CreateAddressArbiter(void);
```

## Callers

- `14000a08 FUN_14000a08`

## Callees

- `14000b70 CreateAddressArbiter`

## Referenced data

- `14000a04 undefined4`
- `140052f4 undefined4`

## Decompiled body

```c
void wrap_CreateAddressArbiter(void)

{
  int *piVar1;
  uint uVar2;
  int local_10;
  
  piVar1 = DAT_14000a04;
  if (*DAT_14000a04 == 0) {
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
