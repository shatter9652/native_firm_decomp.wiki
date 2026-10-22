# `ref_content_0806daa8`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0806daa8` |
| Size | `0x26` bytes |
| Kind | regular |
| Source | [`0806daa8_ref_content_0806daa8.c`](../../../src/Process9/c/0806daa8_ref_content_0806daa8.c) |

## Signature

```c
void ref_content_0806daa8(int param_1,int *param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `08054a90 FUN_08054a90`

## Callees

- `08061b1c FUN_08061b1c`
- `0805bd6c ref_title_0805bd6c`
- `08061b48 FUN_08061b48`

## Referenced strings

```
0809369a "/content"
0809365e "/cmd"
```

## Referenced data

- `0806dad0 undefined4`
- `08095320 undefined4`
- `08095324 undefined4`

## Decompiled body

```c
void ref_content_0806daa8(int param_1,int *param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 *puVar2;
  int *piVar3;
  undefined4 uStack_10;
  
  uStack_10 = param_4;
  ref_title_0805bd6c(param_1,param_2);
  puVar2 = FUN_08061b48(&uStack_10,param_2);
  iVar1 = DAT_0806dad0;
  piVar3 = FUN_08061b1c((int *)(*(int *)*puVar2 + 4),*(short **)(DAT_0806dad0 + 4));
  FUN_08061b1c(piVar3,*(short **)(iVar1 + 8));
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
