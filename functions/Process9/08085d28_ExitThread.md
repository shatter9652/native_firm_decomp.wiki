# `ExitThread`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085d28` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`08085d28_ExitThread.c`](../../../src/Process9/c/08085d28_ExitThread.c) |

## Signature

```c
void nn::svc::ExitThread(void);
```

## Callers

- `080297a0 FUN_080297a0`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x9`

## Decompiled body

```c
void nn::svc::ExitThread(void)

{
  software_interrupt(ExitThread);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
