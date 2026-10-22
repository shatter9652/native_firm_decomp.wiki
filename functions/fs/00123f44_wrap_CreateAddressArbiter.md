# `wrap_CreateAddressArbiter`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00123f44` |
| Size | `0x38` bytes |
| Kind | wrapper (single call) |
| Source | [`00123f44_wrap_CreateAddressArbiter.c`](../../../src/fs/c/00123f44_wrap_CreateAddressArbiter.c) |

## Signature

```c
void wrap_CreateAddressArbiter(void);
```

## Callers

- `00124170 FUN_00124170`

## Callees

- `00124320 CreateAddressArbiter`

## Referenced data

- `00123f7c undefined4`
- `00136090 undefined4`

## Decompiled body

```c
void wrap_CreateAddressArbiter(void)

{
  int *piVar1;
  uint uVar2;
  int local_10;
  
  piVar1 = DAT_00123f7c;
  if (*DAT_00123f7c == 0) {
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
