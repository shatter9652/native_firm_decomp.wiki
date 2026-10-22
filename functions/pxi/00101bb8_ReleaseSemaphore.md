# `ReleaseSemaphore`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00101bb8` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00101bb8_ReleaseSemaphore.c`](../../../src/pxi/c/00101bb8_ReleaseSemaphore.c) |

## Signature

```c
void nn::svc::ReleaseSemaphore(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00102f08 FUN_00102f08`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x16`

## Decompiled body

```c
void nn::svc::ReleaseSemaphore(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(ReleaseSemaphore);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
