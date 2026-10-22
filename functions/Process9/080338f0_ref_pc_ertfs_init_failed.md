# `ref_pc_ertfs_init_failed`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `080338f0` |
| Size | `0x5c` bytes |
| Kind | regular |
| Source | [`080338f0_ref_pc_ertfs_init_failed.c`](../../../src/Process9/c/080338f0_ref_pc_ertfs_init_failed.c) |

## Signature

```c
undefined4 ref_pc_ertfs_init_failed(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `08032fe4 wrap_pc_ertfs_init_failed`

## Callees

- `08058a3c FUN_08058a3c`
- `08033db4 FUN_08033db4`
- `08033a48 FUN_08033a48`
- `0806110e thunk_FUN_0806110e`
- `0803398c FUN_0803398c`
- `080577fc FUN_080577fc`
- `08034710 FUN_08034710`
- `08055a9c FUN_08055a9c`

## Referenced strings

```
08033950 "pc_ertfs_init failed"
```

## Referenced data

- `0803394c undefined4`

## Decompiled body

```c
undefined4
ref_pc_ertfs_init_failed
          (undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  int *piVar2;
  uint uVar3;
  undefined4 uStack_10;
  undefined4 uStack_c;
  
  uStack_10 = param_3;
  uStack_c = param_4;
  thunk_FUN_0806110e(DAT_0803394c,0,0x68);
  iVar1 = FUN_08034710();
  if (iVar1 == 0) {
    FUN_080577fc("pc_ertfs_init failed",1);
    return 0;
  }
  uVar3 = 0;
  do {
    iVar1 = FUN_08058a3c(uVar3);
    if (iVar1 != 0) {
      FUN_08055a9c((char)uVar3,(undefined1 *)&uStack_10,0);
      iVar1 = FUN_08033db4(uVar3);
      if (iVar1 == 0) {
        return 0;
      }
      piVar2 = (int *)FUN_0803398c(uVar3);
      iVar1 = FUN_08033a48((byte *)&uStack_10,piVar2);
      if (iVar1 == 0) {
        return 0;
      }
    }
    uVar3 = uVar3 + 1;
    if (0x19 < (int)uVar3) {
      return 1;
    }
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
