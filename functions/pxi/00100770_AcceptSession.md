# `AcceptSession`

| | |
|---|---|
| Module | [`pxi`](../../processes/pxi.md) |
| Address | `00100770` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`00100770_AcceptSession.c`](../../../src/pxi/c/00100770_AcceptSession.c) |

## Signature

```c
void nn::svc::AcceptSession(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `001000ac ref_PxiFS0`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x4a`

## Decompiled body

```c
void nn::svc::AcceptSession(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(AcceptSession);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
