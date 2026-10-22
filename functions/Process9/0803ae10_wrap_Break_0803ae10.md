# `wrap_Break_0803ae10`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803ae10` |
| Size | `0x1c` bytes |
| Kind | wrapper (single call) |
| Source | [`0803ae10_wrap_Break_0803ae10.c`](../../../src/Process9/c/0803ae10_wrap_Break_0803ae10.c) |

## Signature

```c
undefined4 * wrap_Break_0803ae10(undefined4 *param_1);
```

## Callers

- `0803adc4 wrap_Break_0803ae10_0803adc4`
- `08068040 FUN_08068040`

## Callees

- `08061bfc wrap_Break_08061bfc`

## Referenced data

- `0803ae2c undefined4`
- `0809276c undefined *`

## Decompiled body

```c
undefined4 * wrap_Break_0803ae10(undefined4 *param_1)

{
  *param_1 = DAT_0803ae2c;
  if ((param_1[7] != 0) || (param_1[8] == 0)) {
    wrap_Break_08061bfc();
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
