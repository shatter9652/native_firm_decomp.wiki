# `ref_Loader`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00101134` |
| Size | `0x44` bytes |
| Kind | regular |
| Source | [`00101134_ref_Loader.c`](../../../src/pm/c/00101134_ref_Loader.c) |

## Signature

```c
uint ref_Loader(void);
```

## Callers

- `00100524 SetResourceLimitValues`

## Callees

- `00103780 FUN_00103780`
- `00103690 FUN_00103690`
- `00101c54 FUN_00101c54`

## Referenced strings

```
00106184 "Loader"
```

## Referenced data

- `00101178 undefined4`

## Decompiled body

```c
uint ref_Loader(void)

{
  undefined4 uVar1;
  uint uVar2;
  undefined4 local_10;
  
  local_10 = 0;
  uVar1 = FUN_00103780(DAT_00101178);
  uVar2 = FUN_00103690(&local_10,DAT_00101178,uVar1,0);
  if ((uVar2 & 0x80000000) == 0) {
    FUN_00101c54(local_10);
  }
  return uVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
