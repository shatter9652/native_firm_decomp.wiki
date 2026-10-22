# `wrap_CreateAddressArbiter`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00100f78` |
| Size | `0x38` bytes |
| Kind | wrapper (single call) |
| Source | [`00100f78_wrap_CreateAddressArbiter.c`](../../../src/pm/c/00100f78_wrap_CreateAddressArbiter.c) |

## Signature

```c
void wrap_CreateAddressArbiter(void);
```

## Callers

- `00100a30 FUN_00100a30`

## Callees

- `001013f4 CreateAddressArbiter`

## Referenced data

- `00100fb0 undefined4`
- `0010716c undefined4`

## Decompiled body

```c
void wrap_CreateAddressArbiter(void)

{
  int *piVar1;
  uint uVar2;
  int local_10;
  
  piVar1 = DAT_00100fb0;
  if (*DAT_00100fb0 == 0) {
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
