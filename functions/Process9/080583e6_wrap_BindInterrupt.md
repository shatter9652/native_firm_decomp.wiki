# `wrap_BindInterrupt`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `080583e6` |
| Size | `0xa` bytes |
| Kind | wrapper (single call) |
| Source | [`080583e6_wrap_BindInterrupt.c`](../../../src/Process9/c/080583e6_wrap_BindInterrupt.c) |

## Signature

```c
void wrap_BindInterrupt(void);
```

## Callers

- `0802ee78 FUN_0802ee78`
- `0802966c FUN_0802966c`
- `08031456 wrap_BindInterrupt_08031456`
- `08028e1c FUN_08028e1c`

## Callees

- `08085cec BindInterrupt`

## Decompiled body

```c
void wrap_BindInterrupt(void)

{
  nn::svc::BindInterrupt();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
