# `wrap_Break_0803dd78`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803dd78` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`0803dd78_wrap_Break_0803dd78.c`](../../../src/Process9/c/0803dd78_wrap_Break_0803dd78.c) |

## Signature

```c
int wrap_Break_0803dd78(void);
```

## Callers

- `08049070 FUN_08049070`

## Callees

- `08061bfc wrap_Break_08061bfc`

## Referenced data

- `0803dd8c undefined4`
- `0809524c undefined4`

## Decompiled body

```c
int wrap_Break_0803dd78(void)

{
  int *piVar1;
  
  piVar1 = DAT_0803dd8c;
  if (*DAT_0803dd8c == 0) {
    wrap_Break_08061bfc();
  }
  return *piVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
