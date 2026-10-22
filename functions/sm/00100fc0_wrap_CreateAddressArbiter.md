# `wrap_CreateAddressArbiter`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `00100fc0` |
| Size | `0x38` bytes |
| Kind | wrapper (single call) |
| Source | [`00100fc0_wrap_CreateAddressArbiter.c`](../../../src/sm/c/00100fc0_wrap_CreateAddressArbiter.c) |

## Signature

```c
void wrap_CreateAddressArbiter(void);
```

## Callers

- `00100a40 FUN_00100a40`

## Callees

- `001010b4 CreateAddressArbiter`

## Referenced data

- `00100ff8 undefined4`
- `00106038 undefined4`

## Decompiled body

```c
void wrap_CreateAddressArbiter(void)

{
  int *piVar1;
  uint uVar2;
  int local_10;
  
  piVar1 = DAT_00100ff8;
  if (*DAT_00100ff8 == 0) {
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
