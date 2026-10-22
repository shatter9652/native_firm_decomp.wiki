# `CancelTimer`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085e10` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`08085e10_CancelTimer.c`](../../../src/Process9/c/08085e10_CancelTimer.c) |

## Signature

```c
void nn::svc::CancelTimer(void);
```

## Callers

- `08033a34 FUN_08033a34`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x1c`

## Decompiled body

```c
void nn::svc::CancelTimer(void)

{
  software_interrupt(CancelTimer);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
