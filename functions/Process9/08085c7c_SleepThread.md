# `SleepThread`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085c7c` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`08085c7c_SleepThread.c`](../../../src/Process9/c/08085c7c_SleepThread.c) |

## Signature

```c
void nn::svc::SleepThread(void);
```

## Callers

- `080605a8 FUN_080605a8`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0xa`

## Decompiled body

```c
void nn::svc::SleepThread(void)

{
  software_interrupt(SleepThread);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
