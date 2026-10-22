# `ref_content`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08051de0` |
| Size | `0x20` bytes |
| Kind | regular |
| Source | [`08051de0_ref_content.c`](../../../src/Process9/c/08051de0_ref_content.c) |

## Signature

```c
void ref_content(int param_1,int *param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `0806c2b8 FUN_0806c2b8`

## Callees

- `08061b1c FUN_08061b1c`
- `0805bd6c ref_title_0805bd6c`
- `08061b48 FUN_08061b48`

## Referenced strings

```
0809369a "/content"
```

## Referenced data

- `08051e00 undefined4`
- `08095320 undefined4`

## Decompiled body

```c
void ref_content(int param_1,int *param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 *puVar1;
  undefined4 uStack_10;
  
  uStack_10 = param_4;
  ref_title_0805bd6c(param_1,param_2);
  puVar1 = FUN_08061b48(&uStack_10,param_2);
  FUN_08061b1c((int *)(*(int *)*puVar1 + 4),*(short **)(DAT_08051e00 + 4));
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
