# `wrap_title`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `080427b4` |
| Size | `0x3a` bytes |
| Kind | wrapper (single call) |
| Source | [`080427b4_wrap_title.c`](../../../src/Process9/c/080427b4_wrap_title.c) |

## Signature

```c
uint wrap_title(int *param_1,undefined4 param_2,uint param_3,int param_4,int param_5);
```

## Callers

- `08041af8 FUN_08041af8`

## Callees

- `080423c0 ref_title`

## Referenced data

- `080427f0 undefined4`
- `080427f4 undefined4`

## Decompiled body

```c
uint wrap_title(int *param_1,undefined4 param_2,uint param_3,int param_4,int param_5)

{
  uint uVar1;
  int iVar2;
  uint uVar3;
  bool bVar4;
  int aiStack_30 [6];
  uint local_18;
  int local_14;
  
  uVar3 = (param_5 + DAT_080427f0 & ~DAT_080427f0) + 0x14000;
  uVar1 = ref_title(param_1,aiStack_30);
  if ((-1 < (int)uVar1) &&
     (iVar2 = param_4 - (uint)(param_3 < uVar3), bVar4 = local_18 < param_3 - uVar3,
     uVar1 = DAT_080427f4,
     (int)((local_14 - iVar2) - (uint)bVar4) < 0 ==
     (SBORROW4(local_14,iVar2) != SBORROW4(local_14 - iVar2,(uint)bVar4)))) {
    uVar1 = 0;
  }
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
