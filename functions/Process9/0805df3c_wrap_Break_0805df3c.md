# `wrap_Break_0805df3c`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0805df3c` |
| Size | `0x18` bytes |
| Kind | wrapper (single call) |
| Source | [`0805df3c_wrap_Break_0805df3c.c`](../../../src/Process9/c/0805df3c_wrap_Break_0805df3c.c) |

## Signature

```c
undefined4 * wrap_Break_0805df3c(uint param_1);
```

## Callers

- `08077e44 FUN_08077e44`
- `08078b2e FUN_08078b2e`
- `08078064 FUN_08078064`
- `080780b0 FUN_080780b0`
- `0805387c FUN_0805387c`
- `08078b16 FUN_08078b16`
- `0802f0a0 FUN_0802f0a0`
- `08077e68 FUN_08077e68`

## Callees

- `08061bfc wrap_Break_08061bfc`

## Referenced data

- `0805df54 undefined4`
- `080ec6f8 undefined4`

## Decompiled body

```c
undefined4 * wrap_Break_0805df3c(uint param_1)

{
  if ((param_1 & 0xff00) != 0x100) {
    wrap_Break_08061bfc();
    do {
                    /* WARNING: Do nothing block with infinite loop */
    } while( true );
  }
  return DAT_0805df54;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
