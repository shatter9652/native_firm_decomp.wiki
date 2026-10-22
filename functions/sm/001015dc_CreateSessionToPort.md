# `CreateSessionToPort`

| | |
|---|---|
| Module | [`sm`](../../processes/sm.md) |
| Address | `001015dc` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`001015dc_CreateSessionToPort.c`](../../../src/sm/c/001015dc_CreateSessionToPort.c) |

## Signature

```c
void nn::svc::CreateSessionToPort(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `00102dfc FUN_00102dfc`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x48`

## Decompiled body

```c
void nn::svc::CreateSessionToPort(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(CreateSessionToPort);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
