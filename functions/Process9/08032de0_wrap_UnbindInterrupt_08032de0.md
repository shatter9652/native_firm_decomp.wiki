# `wrap_UnbindInterrupt_08032de0`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08032de0` |
| Size | `0x8` bytes |
| Kind | wrapper (single call) |
| Source | [`08032de0_wrap_UnbindInterrupt_08032de0.c`](../../../src/Process9/c/08032de0_wrap_UnbindInterrupt_08032de0.c) |

## Signature

```c
void wrap_UnbindInterrupt_08032de0(void);
```

## Callers

- `0802ff4c FUN_0802ff4c`

## Callees

- `08058a5c wrap_UnbindInterrupt`

## Decompiled body

```c
void wrap_UnbindInterrupt_08032de0(void)

{
  wrap_UnbindInterrupt();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
