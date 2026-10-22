# `CreateSemaphore`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `001021f8` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`001021f8_CreateSemaphore.c`](../../../src/sm/c/001021f8_CreateSemaphore.c) |

## Signature

```c
void nn::svc::CreateSemaphore(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00100afc FUN_00100afc`
- `001017e0 FUN_001017e0`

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
