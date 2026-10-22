# `CreateSemaphore`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00102e48` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00102e48_CreateSemaphore.c`](../../../src/pxi/c/00102e48_CreateSemaphore.c) |

## Signature

```c
void nn::svc::CreateSemaphore(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00103364 FUN_00103364`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x15`

## Decompiled body

```c
void nn::svc::CreateSemaphore(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(CreateSemaphore);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
