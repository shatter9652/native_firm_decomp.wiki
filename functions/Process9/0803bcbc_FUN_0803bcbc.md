# `FUN_0803bcbc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803bcbc` |
| Size | `0x3a` bytes |
| Kind | regular |
| Source | [`0803bcbc_FUN_0803bcbc.c`](../../../src/Process9/c/0803bcbc_FUN_0803bcbc.c) |

## Signature

```c
void FUN_0803bcbc(int param_1);
```

## Callers

- `0803c04c FUN_0803c04c`

## Callees

- `0806192a FUN_0806192a`
- `08061918 FUN_08061918`

## Referenced data

- `0803bcf8 undefined4`
- `0803bcfc undefined4`

## Decompiled body

```c
void FUN_0803bcbc(int param_1)

{
  int iVar1;
  uint uVar2;
  
  iVar1 = *(int *)(param_1 + 4);
  if (*(int *)(iVar1 + 0x3c) << 0x18 < 0) {
    uVar2 = DAT_0803bcfc;
    if (*(char *)(iVar1 + 9) != '\0') {
      uVar2 = DAT_0803bcf8;
    }
    if ((*(uint *)(iVar1 + 0x40) & uVar2) == 0x80000000) {
      FUN_0806192a();
      *(uint *)(iVar1 + 0x3c) = *(uint *)(iVar1 + 0x3c) & 0xffffff7f;
      FUN_08061918();
    }
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
