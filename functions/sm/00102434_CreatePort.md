# `CreatePort`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `00102434` |
| Size | `0x20` bytes |
| Kind | leaf |
| Source | [`00102434_CreatePort.c`](../../../src/sm/c/00102434_CreatePort.c) |

## Signature

```c
void nn::svc::CreatePort(undefined4 *param_1,undefined4 *param_2,undefined4 param_3);
```

## Callers

- `001000a0 ref_srv_pm`
- `00102280 FUN_00102280`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x47`

## Decompiled body

```c
void nn::svc::CreatePort(undefined4 *param_1,undefined4 *param_2,undefined4 param_3)

{
  software_interrupt(CreatePort);
  *param_1 = param_2;
  *param_2 = param_3;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
