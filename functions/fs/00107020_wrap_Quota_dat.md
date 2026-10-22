# `wrap_Quota_dat`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00107020` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`00107020_wrap_Quota_dat.c`](../../../src/fs/c/00107020_wrap_Quota_dat.c) |

## Signature

```c
undefined4 wrap_Quota_dat(void);
```

## Callers

- `0011853c FUN_0011853c`

## Callees

- `00106da4 ref_Quota_dat`

## Decompiled body

```c
undefined4 wrap_Quota_dat(void)

{
  undefined4 uVar1;
  int in_stack_00000000;
  
  if (in_stack_00000000 != 0) {
    uVar1 = ref_Quota_dat();
    return uVar1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
