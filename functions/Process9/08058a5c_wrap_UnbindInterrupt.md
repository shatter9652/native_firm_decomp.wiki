# `wrap_UnbindInterrupt`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08058a5c` |
| Size | `0xa` bytes |
| Kind | wrapper (single call) |
| Source | [`08058a5c_wrap_UnbindInterrupt.c`](../../../src/Process9/c/08058a5c_wrap_UnbindInterrupt.c) |

## Signature

```c
void wrap_UnbindInterrupt(void);
```

## Callers

- `08032de0 wrap_UnbindInterrupt_08032de0`
- `08028e1c FUN_08028e1c`
- `08028ec0 FUN_08028ec0`

## Callees

- `08085cf4 UnbindInterrupt`

## Decompiled body

```c
void wrap_UnbindInterrupt(void)

{
  nn::svc::UnbindInterrupt();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
