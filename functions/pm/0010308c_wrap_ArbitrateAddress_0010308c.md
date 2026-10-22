# `wrap_ArbitrateAddress_0010308c`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `0010308c` |
| Size | `0xc4` bytes |
| Kind | wrapper (single call) |
| Source | [`0010308c_wrap_ArbitrateAddress_0010308c.c`](../../../src/pm/c/0010308c_wrap_ArbitrateAddress_0010308c.c) |

## Signature

```c
void wrap_ArbitrateAddress_0010308c(int *param_1);
```

## Callers

- `00104ea0 FUN_00104ea0`
- `00104a90 FUN_00104a90`
- `00102524 FUN_00102524`
- `00104d78 FUN_00104d78`
- `00104964 FUN_00104964`
- `00104f90 FUN_00104f90`

## Callees

- `00102cec ArbitrateAddress`

## Referenced data

- `00103150 undefined4`
- `0010716c undefined4`

## Decompiled body

```c
void wrap_ArbitrateAddress_0010308c(int *param_1)

{
  bool bVar1;
  undefined4 *puVar2;
  int iVar3;
  
  puVar2 = DAT_00103150;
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
            goto LAB_0010311c;
          }
          bVar1 = (bool)hasExclusiveAccess(param_1);
        } while (!bVar1);
        *param_1 = -1;
LAB_0010311c:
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
