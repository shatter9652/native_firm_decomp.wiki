# `ConnectToPort`

| | |
|---|---|
| Module | [`pm`](../../processes/pm.md) |
| Address | `001013dc` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`001013dc_ConnectToPort.c`](../../../src/pm/c/001013dc_ConnectToPort.c) |

## Signature

```c
void nn::svc::ConnectToPort(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `0010117c FUN_0010117c`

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
