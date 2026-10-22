# `wrap_ArbitrateAddress_00103ae8`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00103ae8` |
| Size | `0xe0` bytes |
| Kind | wrapper (single call) |
| Source | [`00103ae8_wrap_ArbitrateAddress_00103ae8.c`](../../../src/pm/c/00103ae8_wrap_ArbitrateAddress_00103ae8.c) |

## Signature

```c
void wrap_ArbitrateAddress_00103ae8(int *param_1);
```

## Callers

- `00103658 wrap_ArbitrateAddress_00103658`
- `0010352c FUN_0010352c`

## Callees

- `00102cec ArbitrateAddress`

## Referenced data

- `00103bc8 undefined4`
- `0010716c undefined4`

## Decompiled body

```c
void wrap_ArbitrateAddress_00103ae8(int *param_1)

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
        puVar2 = DAT_00103bc8;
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
