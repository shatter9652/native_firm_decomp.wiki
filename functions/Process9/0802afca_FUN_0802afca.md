# `FUN_0802afca`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802afca` |
| Size | `0x16` bytes |
| Kind | wrapper (single call) |
| Source | [`0802afca_FUN_0802afca.c`](../../../src/Process9/c/0802afca_FUN_0802afca.c) |

## Signature

```c
void FUN_0802afca(int *param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `0805a690 FUN_0805a690`
- `0805ac80 FUN_0805ac80`

## Callees

- `0802fe3c FUN_0802fe3c`

## Decompiled body

```c
void FUN_0802afca(int *param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  FUN_0802fe3c(param_2,*param_1,param_1[1],param_1[2],param_3,param_4);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
