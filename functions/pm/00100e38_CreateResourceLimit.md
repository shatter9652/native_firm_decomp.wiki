# `CreateResourceLimit`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `00100e38` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00100e38_CreateResourceLimit.c`](../../../src/pm/c/00100e38_CreateResourceLimit.c) |

## Signature

```c
void nn::svc::CreateResourceLimit(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00100524 SetResourceLimitValues`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x78`

## Decompiled body

```c
void nn::svc::CreateResourceLimit(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(CreateResourceLimit);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
