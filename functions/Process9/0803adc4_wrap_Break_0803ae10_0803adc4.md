# `wrap_Break_0803ae10_0803adc4`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803adc4` |
| Size | `0x1c` bytes |
| Kind | wrapper (single call) |
| Source | [`0803adc4_wrap_Break_0803ae10_0803adc4.c`](../../../src/Process9/c/0803adc4_wrap_Break_0803ae10_0803adc4.c) |

## Signature

```c
void wrap_Break_0803ae10_0803adc4(undefined4 *param_1);
```

## Callers

- `0803acf8 FUN_0803acf8`

## Callees

- `0803ae10 wrap_Break_0803ae10`

## Referenced data

- `0803ade0 undefined4`
- `08092614 undefined *`

## Decompiled body

```c
void wrap_Break_0803ae10_0803adc4(undefined4 *param_1)

{
  *param_1 = DAT_0803ade0;
  (**(code **)(*(int *)param_1[10] + 0xc))((int *)param_1[10],param_1 + 0xc);
  wrap_Break_0803ae10(param_1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
