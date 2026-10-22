# `wrap_Break_0804e1a6`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804e1a6` |
| Size | `0x1e` bytes |
| Kind | wrapper (single call) |
| Source | [`0804e1a6_wrap_Break_0804e1a6.c`](../../../src/Process9/c/0804e1a6_wrap_Break_0804e1a6.c) |

## Signature

```c
void wrap_Break_0804e1a6(uint param_1,int param_2);
```

## Callers

- `08081b36 FUN_08081b36`
- `08081b82 wrap_Break_08081b82`
- `08081b16 FUN_08081b16`
- `08081b5c FUN_08081b5c`
- `08081ad4 FUN_08081ad4`

## Callees

- `08061bfc wrap_Break_08061bfc`

## Decompiled body

```c
void wrap_Break_0804e1a6(uint param_1,int param_2)

{
  if (((param_1 < 0x20000000) || (param_1 + param_2 < param_1)) || (0x30000000 < param_1 + param_2))
  {
    wrap_Break_08061bfc();
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
