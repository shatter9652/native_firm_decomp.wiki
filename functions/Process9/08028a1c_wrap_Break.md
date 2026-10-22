# `wrap_Break`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08028a1c` |
| Size | `0xc` bytes |
| Kind | wrapper (single call) |
| Source | [`08028a1c_wrap_Break.c`](../../../src/Process9/c/08028a1c_wrap_Break.c) |

## Signature

```c
void wrap_Break(void);
```

## Callers

- `08061bfc wrap_Break_08061bfc`

## Callees

- `08085c50 Break`

## Decompiled body

```c
void wrap_Break(void)

{
  nn::svc::Break();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
