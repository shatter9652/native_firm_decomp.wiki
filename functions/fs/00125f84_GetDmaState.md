# `GetDmaState`

| | |
|---|---|
| Module | [`fs`](../../processes/fs.md) |
| Address | `00125f84` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00125f84_GetDmaState.c`](../../../src/fs/c/00125f84_GetDmaState.c) |

## Signature

```c
void nn::svc::GetDmaState(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `0012642c FUN_0012642c`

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
