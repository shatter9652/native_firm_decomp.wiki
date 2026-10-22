# `FUN_0805ffbc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805ffbc` |
| Size | `0x3a` bytes |
| Kind | wrapper (single call) |
| Source | [`0805ffbc_FUN_0805ffbc.c`](../../../src/Process9/c/0805ffbc_FUN_0805ffbc.c) |

## Signature

```c
undefined4 FUN_0805ffbc(int param_1,uint *param_2,uint param_3);
```

## Callers

- `0803793c FUN_0803793c`
- `0803151c FUN_0803151c`
- `0803922e FUN_0803922e`
- `0803159c FUN_0803159c`
- `08034730 FUN_08034730`
- `0808006c FUN_0808006c`
- `080393dc FUN_080393dc`
- `08038eb4 FUN_08038eb4`
- `0805cea8 FUN_0805cea8`
- `08037074 FUN_08037074`
- `08036ff4 FUN_08036ff4`
- `08080530 FUN_08080530`

## Callees

- `08058eee FUN_08058eee`

## Decompiled body

```c
undefined4 FUN_0805ffbc(int param_1,uint *param_2,uint param_3)

{
  int iVar1;
  uint uVar2;
  undefined4 uVar3;
  
  uVar2 = *(uint *)(param_1 + 0x108);
  uVar3 = 0;
  if ((uVar2 == 0) || (uVar2 < param_3)) {
    if ((param_3 < 2) && (iVar1 = FUN_08058eee(param_1), iVar1 != 0)) {
      *(int *)(param_1 + 0xbc) = iVar1;
      *param_2 = 1;
      uVar3 = *(undefined4 *)(iVar1 + 0x24);
    }
  }
  else {
    *(undefined4 *)(param_1 + 0xbc) = 0;
    *param_2 = uVar2;
    uVar3 = *(undefined4 *)(param_1 + 0x104);
  }
  return uVar3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
