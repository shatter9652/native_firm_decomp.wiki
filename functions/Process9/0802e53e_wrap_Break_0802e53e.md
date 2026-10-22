# `wrap_Break_0802e53e`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802e53e` |
| Size | `0x20` bytes |
| Kind | wrapper (single call) |
| Source | [`0802e53e_wrap_Break_0802e53e.c`](../../../src/Process9/c/0802e53e_wrap_Break_0802e53e.c) |

## Signature

```c
uint * wrap_Break_0802e53e(uint *param_1);
```

## Callers

- `0802c63a FUN_0802c63a`

## Callees

- `08061bfc wrap_Break_08061bfc`

## Decompiled body

```c
uint * wrap_Break_0802e53e(uint *param_1)

{
  uint uVar1;
  
  uVar1 = *param_1;
  *param_1 = uVar1 + 0x100;
  if ((uVar1 + 0x100 >> 8 == 0) && (uVar1 = param_1[1], param_1[1] = uVar1 + 1, uVar1 + 1 == 0)) {
    wrap_Break_08061bfc();
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
