# `wrap_Break_0804e2f8`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804e2f8` |
| Size | `0x1a` bytes |
| Kind | wrapper (single call) |
| Source | [`0804e2f8_wrap_Break_0804e2f8.c`](../../../src/Process9/c/0804e2f8_wrap_Break_0804e2f8.c) |

## Signature

```c
void wrap_Break_0804e2f8(int param_1,uint param_2);
```

## Callers

- `0803d638 FUN_0803d638`
- `08057846 FUN_08057846`
- `08057904 FUN_08057904`

## Callees

- `08061bfc wrap_Break_08061bfc`

## Referenced data

- `0804e314 undefined4`

## Decompiled body

```c
void wrap_Break_0804e2f8(int param_1,uint param_2)

{
  if ((param_2 & 3) != 0) {
    wrap_Break_08061bfc();
  }
  *(uint *)(param_1 * 0x1c + DAT_0804e314 + 4) = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
