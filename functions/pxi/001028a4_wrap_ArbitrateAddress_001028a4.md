# `wrap_ArbitrateAddress_001028a4`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `001028a4` |
| Size | `0xc4` bytes |
| Kind | wrapper (single call) |
| Source | [`001028a4_wrap_ArbitrateAddress_001028a4.c`](../../../src/pxi/c/001028a4_wrap_ArbitrateAddress_001028a4.c) |

## Signature

```c
void wrap_ArbitrateAddress_001028a4(int *param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `00101cac ArbitrateAddress`

## Referenced data

- `00102968 undefined4`
- `00105038 undefined4`

## Decompiled body

```c
void wrap_ArbitrateAddress_001028a4(int *param_1)

{
  bool bVar1;
  undefined4 *puVar2;
  int iVar3;
  
  puVar2 = DAT_00102968;
  do {
    iVar3 = *param_1;
    if (iVar3 == -2) {
      nn::svc::ArbitrateAddress(*puVar2,param_1,1,0,0,0);
      return;
    }
    if (iVar3 != -1) {
      if (iVar3 == 0) {
        do {
          iVar3 = *param_1;
          if (iVar3 != 0) {
            ClearExclusiveLocal();
            goto LAB_00102934;
          }
          bVar1 = (bool)hasExclusiveAccess(param_1);
        } while (!bVar1);
        *param_1 = -1;
LAB_00102934:
        if (iVar3 == 0) {
          return;
        }
      }
      else if (iVar3 == 1) {
        return;
      }
    }
    nn::svc::ArbitrateAddress(*puVar2,param_1,1,0,0,0);
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
