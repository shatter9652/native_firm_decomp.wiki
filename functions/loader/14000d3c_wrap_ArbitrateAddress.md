# `wrap_ArbitrateAddress`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14000d3c` |
| Size | `0xe0` bytes |
| Kind | wrapper (single call) |
| Source | [`14000d3c_wrap_ArbitrateAddress.c`](../../../src/loader/c/14000d3c_wrap_ArbitrateAddress.c) |

## Signature

```c
void wrap_ArbitrateAddress(int *param_1);
```

## Callers

- `14001d80 wrap_ArbitrateAddress_14001d80`
- `14002060 FUN_14002060`

## Callees

- `14001be8 ArbitrateAddress`

## Referenced data

- `14000e1c undefined4`
- `140052f4 undefined4`

## Decompiled body

```c
void wrap_ArbitrateAddress(int *param_1)

{
  bool bVar1;
  undefined4 *puVar2;
  
  while (0 < *param_1) {
    bVar1 = (bool)hasExclusiveAccess(param_1);
    if (bVar1) {
      *param_1 = -*param_1;
      return;
    }
  }
  ClearExclusiveLocal();
  do {
    while (*param_1 < 0) {
      bVar1 = (bool)hasExclusiveAccess(param_1);
      if (bVar1) {
        *param_1 = *param_1 + -1;
        puVar2 = DAT_14000e1c;
        do {
          nn::svc::ArbitrateAddress(*puVar2,param_1,1,0,0,0);
          while (0 < *param_1) {
            bVar1 = (bool)hasExclusiveAccess(param_1);
            if (bVar1) {
              *param_1 = 1 - *param_1;
              return;
            }
          }
          ClearExclusiveLocal();
        } while( true );
      }
    }
    ClearExclusiveLocal();
    while (0 < *param_1) {
      bVar1 = (bool)hasExclusiveAccess(param_1);
      if (bVar1) {
        *param_1 = -*param_1;
        return;
      }
    }
    ClearExclusiveLocal();
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
