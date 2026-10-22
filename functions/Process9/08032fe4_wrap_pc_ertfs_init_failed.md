# `wrap_pc_ertfs_init_failed`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08032fe4` |
| Size | `0x8` bytes |
| Kind | wrapper (single call) |
| Source | [`08032fe4_wrap_pc_ertfs_init_failed.c`](../../../src/Process9/c/08032fe4_wrap_pc_ertfs_init_failed.c) |

## Signature

```c
void wrap_pc_ertfs_init_failed(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `08031808 wrap_pc_ertfs_init_failed_08031808`

## Callees

- `080338f0 ref_pc_ertfs_init_failed`

## Decompiled body

```c
void wrap_pc_ertfs_init_failed
               (undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  ref_pc_ertfs_init_failed(param_1,param_2,param_3,param_4);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
