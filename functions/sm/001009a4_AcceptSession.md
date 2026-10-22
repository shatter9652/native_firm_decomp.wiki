# `AcceptSession`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `001009a4` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`001009a4_AcceptSession.c`](../../../src/sm/c/001009a4_AcceptSession.c) |

## Signature

```c
void nn::svc::AcceptSession(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `001000a0 ref_srv_pm`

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
