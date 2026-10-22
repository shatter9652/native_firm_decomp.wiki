# `wrap_BindInterrupt_08031456`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08031456` |
| Size | `0x8` bytes |
| Kind | wrapper (single call) |
| Source | [`08031456_wrap_BindInterrupt_08031456.c`](../../../src/Process9/c/08031456_wrap_BindInterrupt_08031456.c) |

## Signature

```c
void wrap_BindInterrupt_08031456(void);
```

## Callers

- `0802e1e0 FUN_0802e1e0`

## Callees

- `080583e6 wrap_BindInterrupt`

## Decompiled body

```c
void wrap_BindInterrupt_08031456(void)

{
  wrap_BindInterrupt();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
