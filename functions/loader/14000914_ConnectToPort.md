# `ConnectToPort`

| | |
|---|---|
| Module | [`loader`](../../processes/loader.md) |
| Address | `14000914` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`14000914_ConnectToPort.c`](../../../src/loader/c/14000914_ConnectToPort.c) |

## Signature

```c
void nn::svc::ConnectToPort(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `14001994 FUN_14001994`

## Callees

_Leaf: no resolved direct calls._

## Supervisor calls

- `svc 0x2d`

## Decompiled body

```c
void nn::svc::ConnectToPort(undefined4 *param_1,undefined4 param_2)

{
  software_interrupt(ConnectToPort);
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
