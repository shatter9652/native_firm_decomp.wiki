# `AcceptSession`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `001004e8` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`001004e8_AcceptSession.c`](../../../src/pm/c/001004e8_AcceptSession.c) |

## Signature

```c
void nn::svc::AcceptSession(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00100084 ref_pm_app`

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
