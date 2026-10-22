# `GetDmaState`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08085e58` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`08085e58_GetDmaState.c`](../../../src/Process9/c/08085e58_GetDmaState.c) |

## Signature

```c
void nn::svc::GetDmaState(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `0805841c FUN_0805841c`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x57`

## Decompiled body

```c
void nn::svc::GetDmaState(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(GetDmaState);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
