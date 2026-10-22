# `StopDma`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085ea0` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`08085ea0_StopDma.c`](../../../src/Process9/c/08085ea0_StopDma.c) |

## Signature

```c
void nn::svc::StopDma(void);
```

## Callers

- `0805a6ac FUN_0805a6ac`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x56`

## Decompiled body

```c
void nn::svc::StopDma(void)

{
  software_interrupt(StopDma);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
