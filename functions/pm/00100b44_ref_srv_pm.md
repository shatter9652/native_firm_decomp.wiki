# `ref_srv_pm`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00100b44` |
| Size | `0x4c` bytes |
| Kind | regular |
| Source | [`00100b44_ref_srv_pm.c`](../../../src/pm/c/00100b44_ref_srv_pm.c) |

## Signature

```c
int ref_srv_pm(void);
```

## Callers

- `00100084 ref_pm_app`

## Callees

- `00103780 FUN_00103780`
- `00103690 FUN_00103690`
- `0010117c FUN_0010117c`

## Referenced strings

```
0010619d "srv:pm"
```

## Referenced data

- `00100b90 undefined4`
- `00107184 undefined4`
- `00100b94 undefined4`

## Decompiled body

```c
int ref_srv_pm(void)

{
  int iVar1;
  undefined4 uVar2;
  
  if (*DAT_00100b90 == 0) {
    iVar1 = FUN_0010117c();
    if (iVar1 < 0) {
      return iVar1;
    }
    uVar2 = FUN_00103780(DAT_00100b94);
    iVar1 = FUN_00103690(DAT_00100b90,DAT_00100b94,uVar2,0);
    if (iVar1 < 0) {
      return iVar1;
    }
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
