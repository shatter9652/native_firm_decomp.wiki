# `wrap_ArbitrateAddress_00102d30`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00102d30` |
| Size | `0xe0` bytes |
| Kind | wrapper (single call) |
| Source | [`00102d30_wrap_ArbitrateAddress_00102d30.c`](../../../src/pxi/c/00102d30_wrap_ArbitrateAddress_00102d30.c) |

## Signature

```c
void wrap_ArbitrateAddress_00102d30(int *param_1);
```

## Callers

- `00101ef0 FUN_00101ef0`
- `001023e0 wrap_ArbitrateAddress_001023e0`

## Callees

- `00101cac ArbitrateAddress`

## Referenced data

- `00102e10 undefined4`
- `00105038 undefined4`

## Decompiled body

```c
void wrap_ArbitrateAddress_00102d30(int *param_1)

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
        puVar2 = DAT_00102e10;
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
