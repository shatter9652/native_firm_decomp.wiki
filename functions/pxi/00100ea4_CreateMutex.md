# `CreateMutex`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00100ea4` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00100ea4_CreateMutex.c`](../../../src/pxi/c/00100ea4_CreateMutex.c) |

## Signature

```c
void nn::svc::CreateMutex(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00100a8c FUN_00100a8c`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x13`

## Decompiled body

```c
void nn::svc::CreateMutex(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(CreateMutex);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
