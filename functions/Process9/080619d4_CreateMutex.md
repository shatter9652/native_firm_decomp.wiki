# `CreateMutex`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `080619d4` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`080619d4_CreateMutex.c`](../../../src/Process9/c/080619d4_CreateMutex.c) |

## Signature

```c
void nn::svc::CreateMutex(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `0803074c wrap_CreateMutex`
- `08028208 FUN_08028208`
- `080356e4 FUN_080356e4`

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
