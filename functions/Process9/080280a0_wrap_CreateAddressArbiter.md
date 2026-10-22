# `wrap_CreateAddressArbiter`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `080280a0` |
| Size | `0x1e` bytes |
| Kind | wrapper (single call) |
| Source | [`080280a0_wrap_CreateAddressArbiter.c`](../../../src/Process9/c/080280a0_wrap_CreateAddressArbiter.c) |

## Signature

```c
void wrap_CreateAddressArbiter(undefined4 param_1,undefined4 param_2);
```

## Callers

- `080858a8 FUN_080858a8`

## Callees

- `0808597c CreateAddressArbiter`

## Referenced data

- `080280c0 undefined4`
- `08094f54 undefined4`

## Decompiled body

```c
void wrap_CreateAddressArbiter(undefined4 param_1,undefined4 param_2)

{
  int *piVar1;
  int iVar2;
  int local_10;
  
  piVar1 = DAT_080280c0;
  local_10 = *DAT_080280c0;
  if (local_10 == 0) {
    iVar2 = nn::svc::CreateAddressArbiter(&local_10,param_2);
    if (-1 < iVar2) {
      *piVar1 = local_10;
    }
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
