# `wrap_ArbitrateAddress_00124dc8`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00124dc8` |
| Size | `0xe0` bytes |
| Kind | wrapper (single call) |
| Source | [`00124dc8_wrap_ArbitrateAddress_00124dc8.c`](../../../src/fs/c/00124dc8_wrap_ArbitrateAddress_00124dc8.c) |

## Signature

```c
void wrap_ArbitrateAddress_00124dc8(int *param_1);
```

## Callers

- `0011e2e0 wrap_ArbitrateAddress_0011e2e0`

## Callees

- `0011daa0 ArbitrateAddress`

## Referenced data

- `00124ea8 undefined4`
- `00136090 undefined4`

## Decompiled body

```c
void wrap_ArbitrateAddress_00124dc8(int *param_1)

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
        puVar2 = DAT_00124ea8;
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
