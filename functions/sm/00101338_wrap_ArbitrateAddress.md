# `wrap_ArbitrateAddress`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `00101338` |
| Size | `0xe0` bytes |
| Kind | wrapper (single call) |
| Source | [`00101338_wrap_ArbitrateAddress.c`](../../../src/sm/c/00101338_wrap_ArbitrateAddress.c) |

## Signature

```c
void wrap_ArbitrateAddress(int *param_1);
```

## Callers

- `00101640 FUN_00101640`
- `00102104 wrap_ArbitrateAddress_00102104`

## Callees

- `00101c34 ArbitrateAddress`

## Referenced data

- `00101418 undefined4`
- `00106038 undefined4`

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
        puVar2 = DAT_00101418;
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
