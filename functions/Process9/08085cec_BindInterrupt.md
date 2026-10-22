# `BindInterrupt`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085cec` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`08085cec_BindInterrupt.c`](../../../src/Process9/c/08085cec_BindInterrupt.c) |

## Signature

```c
void nn::svc::BindInterrupt(void);
```

## Callers

- `0802971c FUN_0802971c`
- `080583e6 wrap_BindInterrupt`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x50`

## Decompiled body

```c
void nn::svc::BindInterrupt(void)

{
  software_interrupt(BindInterrupt);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
