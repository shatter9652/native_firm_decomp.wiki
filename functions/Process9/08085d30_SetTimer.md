# `SetTimer`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085d30` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`08085d30_SetTimer.c`](../../../src/Process9/c/08085d30_SetTimer.c) |

## Signature

```c
void nn::svc::SetTimer(void);
```

## Callers

- `0802c562 FUN_0802c562`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x1b`

## Decompiled body

```c
void nn::svc::SetTimer(void)

{
  software_interrupt(SetTimer);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
