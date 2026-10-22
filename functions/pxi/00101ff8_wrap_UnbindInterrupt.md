# `wrap_UnbindInterrupt`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00101ff8` |
| Size | `0x9c` bytes |
| Kind | wrapper (single call) |
| Source | [`00101ff8_wrap_UnbindInterrupt.c`](../../../src/pxi/c/00101ff8_wrap_UnbindInterrupt.c) |

## Signature

```c
int wrap_UnbindInterrupt(int param_1,int param_2,int param_3);
```

## Callers

- `00100a8c FUN_00100a8c`
- `00100d28 FUN_00100d28`

## Callees

- `00102c4c UnbindInterrupt`

## Referenced data

- `00102094 undefined4`

## Decompiled body

```c
int wrap_UnbindInterrupt(int param_1,int param_2,int param_3)

{
  int iVar1;
  int iVar2;
  
  iVar2 = DAT_00102094;
  if (param_2 != 0) {
    *(ushort *)(DAT_00102094 + 4) = *(ushort *)(DAT_00102094 + 4) & 0x8004;
    iVar1 = nn::svc::UnbindInterrupt(0x53);
    if (iVar1 < 0) {
      return iVar1;
    }
  }
  if (param_3 != 0) {
    *(ushort *)(iVar2 + 4) = *(ushort *)(iVar2 + 4) & 0x8400;
    iVar1 = nn::svc::UnbindInterrupt(0x52,param_3);
    if (iVar1 < 0) {
      return iVar1;
    }
  }
  if (param_1 != 0) {
    *(byte *)(iVar2 + 3) = *(byte *)(iVar2 + 3) & 0x7f;
    iVar2 = nn::svc::UnbindInterrupt(0x50,param_1);
    if (iVar2 < 0) {
      return iVar2;
    }
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
