# `UnbindInterrupt`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085cf4` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`08085cf4_UnbindInterrupt.c`](../../../src/Process9/c/08085cf4_UnbindInterrupt.c) |

## Signature

```c
void nn::svc::UnbindInterrupt(void);
```

## Callers

- `0802ac18 FUN_0802ac18`
- `08058a5c wrap_UnbindInterrupt`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x51`

## Decompiled body

```c
void nn::svc::UnbindInterrupt(void)

{
  software_interrupt(UnbindInterrupt);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
