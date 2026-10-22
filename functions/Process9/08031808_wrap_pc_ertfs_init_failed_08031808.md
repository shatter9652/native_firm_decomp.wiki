# `wrap_pc_ertfs_init_failed_08031808`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08031808` |
| Size | `0xe` bytes |
| Kind | wrapper (single call) |
| Source | [`08031808_wrap_pc_ertfs_init_failed_08031808.c`](../../../src/Process9/c/08031808_wrap_pc_ertfs_init_failed_08031808.c) |

## Signature

```c
bool wrap_pc_ertfs_init_failed_08031808(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `0802f61c FUN_0802f61c`
- `0802f660 FUN_0802f660`

## Callees

- `08032fe4 wrap_pc_ertfs_init_failed`

## Decompiled body

```c
bool wrap_pc_ertfs_init_failed_08031808
               (undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  
  iVar1 = wrap_pc_ertfs_init_failed(param_1,param_2,param_3,param_4);
  return iVar1 == 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
